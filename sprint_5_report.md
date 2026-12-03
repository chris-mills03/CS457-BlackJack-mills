# Sprint 5 — Impairment & Reconnection Testing, Architecture & Retrospective

**Author:** Christopher Aidan Mills
**Course:** CS 457 — Computer Networks
**Sprint:** 5 — Link Degradation Testing, Stateful Reconnection & Final Submission

| Deliverable | File |
|---|---|
| This report (Part A + Part B) | `sprint_5_report.md` |
| Degraded-link capture | [`sprint_5_degraded_network.pcap`](sprint_5_degraded_network.pcap) |
| Video walkthrough | TODO: [`sprint_5_video_walkthrough.mp4`](sprint_5_video_walkthrough.mp4) or a streamable link |
| Codebase and earlier sprint docs | See [`README.md`](README.md) |

---

# Part A — Impairment & Stateful Reconnection Testing

## A.1 Test setup

The Sprint 4 lab was reused unchanged: one router (`cm-R1`) with Client 1 on
192.168.10.0/24 (Gi0/1), Client 2 on 192.168.11.0/24 (Gi0/2) and the game
server on 192.168.20.0/24 (Gi0/3, `cm-Server` = 192.168.20.100). The
impairment was applied to the **R1 Gi0/3 ↔ cm-Server** link, so every game
message between either client and the server crosses the degraded link.

### CML link condition

| Parameter | Value applied |
|---|---|
| Link | `cm-R1` Gi0/3 ↔ `cm-Server` eth0 |
| Latency | TODO ms (required 100–250 ms) |
| Jitter | TODO ms (required 20 ms) |
| Packet loss | TODO % (required 5–10 %) |

![CML link condition on Gi0/3](screenshots/sprint5_link_condition.png)

> **TODO:** screenshot of the Link Condition panel showing these values,
> saved as `screenshots/sprint5_link_condition.png`.

**Check that the impairment is active.** Ping the server from Client 1
before and after applying the condition. The round-trip time should jump by
about the configured latency, and a few replies should be missing:

```text
TODO: cm-Client1$ ping -c 20 192.168.20.100   (before: ~3 ms, 0% loss)
TODO: cm-Client1$ ping -c 20 192.168.20.100   (after: ~100+ ms, some loss)
```

### Test procedure

1. Start a capture on the impaired link (R1 Gi0/3 ↔ cm-Server).
2. Start `server.py` on `cm-Server` and both clients by hostname
   (`-i server.mills.edu`).
3. Play several rounds under the impairment: bets, hits, stands and dealer
   turns, so the stream carries many `STATE_UPDATE` broadcasts.
4. Mid-round, press **Ctrl+C** on Client 1 (abrupt drop), wait about 10–20 s,
   and rerun Client 1 with the same name to confirm the session resumes.
5. Stop the capture and save it as `sprint_5_degraded_network.pcap`.

## A.2 Wireshark link-degradation analysis

**File:** [`sprint_5_degraded_network.pcap`](sprint_5_degraded_network.pcap).
Game traffic is TCP port 5457 (filter `tcp.port == 5457`).

### Summary of the capture

| Measure | Value |
|---|---|
| Capture duration / frames | TODO |
| Game (TCP 5457) segments | TODO |
| `tcp.analysis.retransmission` | TODO |
| `tcp.analysis.fast_retransmission` | TODO |
| `tcp.analysis.duplicate_ack` | TODO |
| `tcp.analysis.out_of_order` / `lost_segment` | TODO |
| Typical RTT to the server (`tcp.analysis.ack_rtt`) | TODO ms |

### A.2.1 TCP retransmissions (`tcp.analysis.retransmission`)

![Retransmissions](screenshots/sprint5_retransmissions_annotated.png)

TODO: annotated screenshot plus 2–3 sentences, for example: frame N carries
a `STATE_UPDATE` from 192.168.20.100:5457. The link drops it, no ACK comes
back within the retransmission timeout (RTO), and the server re-sends the
same bytes (same sequence number) in frame M about ___ ms later.

### A.2.2 Duplicate ACKs and out-of-order delivery (`tcp.analysis.duplicate_ack`)

![Duplicate ACKs](screenshots/sprint5_dup_acks_annotated.png)

TODO: annotated screenshot plus explanation. When a segment is lost but
later ones arrive, the receiver keeps acknowledging the last in-order byte.
Each extra copy of that ACK is a duplicate ACK (`[TCP Dup ACK N#M]`). After
three duplicates the sender does a fast retransmission without waiting for
the RTO, and the receiver's next ACK jumps forward past the filled gap.

### A.2.3 Timeouts and round-trip delay

![RTT and delays](screenshots/sprint5_rtt_annotated.png)

TODO: annotated screenshot (for example a `MOVE` and the `STATE_UPDATE` it
triggers, with the **Time delta from previous displayed frame** column, or
Statistics → TCP Stream Graphs → Round Trip Time). Note:

- normal RTT without impairment: ~3 ms (Sprint 4 ping)
- RTT under impairment: ___ ms (latency ± jitter)
- longest stall caused by a retransmission timeout: ___ ms

### A.2.4 What this shows about the game

TCP hides the loss from the application. Every message still arrives
exactly once and in order, because the receiver holds out-of-order data
until the gap is filled. The newline-delimited framing (`extract_frames`)
also handles the uneven reads this creates: frames split across reads, or
several frames in one read. The cost is **latency**: a lost segment delays
every message behind it until the retransmission arrives (head-of-line
blocking). Players see this as an occasional pause before the table
redraws. No message is lost, duplicated or misparsed, and the game state
stays consistent on both clients.

TODO: confirm with what you saw (for example, "the game stayed playable;
the longest pause was about ___ s").

## A.3 Stateful disconnect & reconnect

### How it works

| Step | What happens | Where in the code |
|---|---|---|
| 1. Abrupt drop | Ctrl+C on the client closes the socket with **SO_LINGER = 0**, which sends a TCP RST instead of a FIN. No `DISCONNECT` message is sent. Closing the terminal or killing the process gives EOF (FIN). A dead link is caught by TCP keepalive after about 25 s. | `client.py` `abort_connection()`; `server.py` `enable_keepalive()` |
| 2. Exception caught | `recv()` raises `ConnectionResetError` (or a send raises `BrokenPipeError`). The server catches it, closes and unregisters that socket only, and keeps running. | `server.py` `BlackjackServer._read()` / `_write()` |
| 3. State preserved | The player is marked `TEMPORARILY_DISCONNECTED`. Their cards, bet, balance, win/loss record, the active turn and the round all stay in memory. The server logs everything it is holding (`PRESERVED STATE`) and starts a 60 s grace timer. | `BlackjackGame.handle_drop()`, `log_preserved_state()` |
| 4. Other player notified | A `STATE_UPDATE` tells Client 2 who dropped and why, plus a countdown (`rejoin_seconds_left`), with reminders at 30 s and 10 s. Client 2 still can't act out of turn (`NOT_YOUR_TURN`). | `handle_drop()`, `tick()` |
| 5. Reconnect | The player reruns `client.py` with the same `-n` name. The `CONNECT` alias matches the held seat, so the new socket is attached to it (a stale half-open socket from the same IP is replaced). | `BlackjackGame._on_connect()`, `_rejoin()` |
| 6. Resume | The server sends `GAME_START` (seat and rules) to the returning client, then **`STATE_RESUME`** (the full table) to **both** clients. Play continues from the same turn. | `_rejoin()` → `broadcast_state(msg_type="STATE_RESUME")` |
| 7. Timeout | If the player doesn't return within 60 s, they forfeit and the other player gets `GAME_OVER` (`WIN_BY_FORFEIT`). | `tick()` → `_forfeit()` |

### A.3.1 Abrupt disconnection: Client 1 console

```text
TODO: paste from cm-Client1, e.g.
^C
Ctrl+C: connection dropped (no DISCONNECT sent). Your seat is held for 60 s.
To rejoin with your saved state, run:
  python3 client.py -i server.mills.edu -p 5457 -n Alice
```

### A.3.2 Server catches the exception and preserves state

```text
TODO: paste from cm-Server, e.g.
[WARNING] <Alice@192.168.10.2:...> connection lost abruptly: caught ConnectionResetError: [Errno 104] Connection reset by peer
[WARNING] Alice (PLAYER_1) dropped: ConnectionResetError -> TEMPORARILY_DISCONNECTED, holding seat for 60s
[INFO] PRESERVED STATE: round _/5, phase PLAYER_TURN, active PLAYER_1, dealer [...]
[INFO] PRESERVED STATE: PLAYER_1 Alice: balance ___, bet ___, cards [...] ... [TEMPORARILY_DISCONNECTED]
[INFO] PRESERVED STATE: PLAYER_2 Bob: ... [connected]
```

### A.3.3 Client 2 is notified and waits

```text
TODO: paste from cm-Client2: the "** TEMPORARILY DISCONNECTED (__s to rejoin) **"
row, "Last event: Alice disconnected (ConnectionResetError)...", and
"Waiting for Alice to reconnect, __s left..."
```

### A.3.4 Reconnection: `STATE_RESUME` without state loss

```text
TODO: paste from cm-Server:
[INFO] Alice rejoined as PLAYER_1 from 192.168.10.2:... after __s; re-attached socket to the held session
[INFO] STATE_RESUME [PLAYER_TURN r_] Alice reconnected after __s. Game resumed
[INFO] PRESERVED STATE: ... (same cards, bet and balance as before the drop)
```

```text
TODO: paste from cm-Client1 after rerunning: the STATE_RESUME banner and the table
```

**Result.** TODO: confirm in one or two sentences that the balance, bet,
cards, round and active turn after `STATE_RESUME` match the `PRESERVED
STATE` lines logged at the drop, and that the next move was accepted.

![Reconnection consoles](screenshots/sprint5_reconnect_consoles.png)

> **TODO (optional):** one screenshot with all three consoles during the
> resume.

---

# Part B — Architectural Choices & Project Retrospective

## B.1 Concurrency model: `selectors` (server) vs. threads

The server uses a **single-threaded, non-blocking event loop** built on
`selectors.DefaultSelector` (epoll on Linux). The listening socket and every
client socket are non-blocking and registered with one selector. Each pass
of the loop handles only the sockets that are ready, then goes back to
`select()`. The full design is in
[`sprint_2_concurrency.md`](sprint_2_concurrency.md).

### Why selectors fit this game

Blackjack is **turn-based**: at any moment only one player is allowed to
act, and the dealer acts after both. There is no CPU-heavy work that would
benefit from running in parallel. Concurrency here means *I/O multiplexing*
(listening to two sockets at once), not parallel computation, and that is
what `select`/`epoll` exists for.

### Trade-off comparison

| Concern | Thread per client | `selectors` event loop (chosen) |
|---|---|---|
| **Resource overhead** | One OS thread per client, each with its own stack (8 MB virtual by default on Linux). Fine for 2 clients, costly at scale. | One thread total. Each client costs a small record (socket plus two `bytearray` buffers). |
| **Context switching** | The OS switches between threads, including threads that are just blocked in `recv()`. | No thread switches. The loop runs only the handlers for sockets that are ready. |
| **Synchronization** | The game state (deck, hands, turn, balances) is shared, so every access needs a `threading.Lock`. A missed lock is a race, and two locks can deadlock. A `queue.Queue` to one game thread avoids this, but adds a hop. | **None needed.** Each event is handled completely before the next starts, so "is it your turn?" and "apply the move" can't be interleaved. |
| **State isolation** | Each thread owns its socket, but the game state is shared memory that any thread can change. | Each connection's buffers are owned by its `ClientConn`, and the game state is changed only by the FSM, one event at a time. |
| **Blocking risk** | One slow `sendall()` blocks only that client's thread. | Any blocking call would stall everyone, so the server never blocks: output goes to a per-client buffer and is flushed when the socket is writable (`EVENT_WRITE`). |
| **Timers** | Usually a separate timer thread (more locking). | The rejoin timer is checked in `tick()` every loop pass (`select(timeout=1.0)`), in the same thread. |
| **Scalability** | Limited by threads and lock contention. In CPython the GIL also means threads don't run Python code in parallel. | Thousands of idle connections are cheap with epoll. The limit would be one CPU core, which a card game doesn't come close to. |
| **Code complexity** | Simpler straight-line `recv()` loops. | Must manage partial reads and writes explicitly (input/output buffers, `EVENT_WRITE`). That framing work was needed anyway for TCP. |

**Concrete payoffs in this project.**

- **Simultaneous moves.** If both players send `MOVE` at the same moment,
  the loop handles them one after the other. The second is checked against
  the updated state and gets `NOT_YOUR_TURN`, with no lock involved.
- **Disconnects in the middle of a handler.** A disconnect detected while
  sending is put in a queue (`pending_drops`) and handled after the current
  event finishes. The FSM is never re-entered from inside one of its own
  handlers.

### The client uses two threads

The client is a different case. It must wait on the **keyboard** and the
**socket** at the same time, and `select()` can't wait on console input on
Windows. So the client uses the main thread for the socket receive loop and
a daemon thread for `stdin`. The only shared resources are the socket's send
path and the screen, and each is protected by one lock (`send_lock`, and the
lock inside `Display`). There is no shared game state on the client: it
just redraws from the server's latest snapshot.

## B.2 Python standard-library modules used

No third-party packages are used. Every module is part of the Python 3.10
standard library, so the code runs on the Alpine CML nodes after only
`apk add python3`.

| Module | Used in | Why it was chosen / what it does here |
|---|---|---|
| `socket` | server, client | TCP sockets (`AF_INET`, `SOCK_STREAM`), `gethostbyname()` for the required DNS lookup, `SO_REUSEADDR` for quick server restarts, `SO_KEEPALIVE` + `TCP_KEEPIDLE/INTVL/CNT` to detect dead peers, `SO_LINGER` for the client's abortive (RST) close |
| `selectors` | server | Portable wrapper over epoll/kqueue/select for the single-threaded event loop (B.1) |
| `threading` | client, tests, demo | Client keyboard thread plus `Lock`s for sending and printing; the tests and demo run the server and readers in background threads |
| `json` | server, client | The protocol's serialization. `separators=(",", ":")` gives compact output with no raw newlines, which the `\n` framing depends on |
| `argparse` | server, client, demo | The required `-h`, `-i`, `-p` flags plus `-n`, with automatic help text and a custom `port_number` type that rejects bad ports |
| `sys` | server, client | `sys.exit(1)` on DNS failure (required), exit codes, stdout encoding check for the card art |
| `logging` | server | Timestamped, leveled server log (`INFO` for FSM transitions, `WARNING` for drops) instead of `print` |
| `time` | server, client | `time.time()` for protocol timestamps; `time.monotonic()` for the 60 s rejoin timer, which doesn't jump if the system clock changes |
| `random` | server | Deck shuffle; the FSM takes an injected `Random` so tests can control it |
| `re` | server, client | Alias validation `^[A-Za-z0-9_]{1,16}$` |
| `enum` | server | `State` enum: the FSM states as named constants instead of strings |
| `struct` | client, tests | Packs the `SO_LINGER` option (`struct.pack("ii", 1, 0)`) |
| `os` | client | Detects whether ANSI color is safe (`NO_COLOR`, Windows Terminal) |
| `unittest` | tests | Test runner with no extra dependencies; 35 tests cover framing, the FSM, reconnection and real-socket edge cases |
| `subprocess` | demo | Launches the server and two clients for the scripted gameplay log |

## B.3 Project retrospective

> **TODO (Chris):** this is a first draft from what happened in the
> project. Edit it so it says what *you* think. Graders look for honest
> reflection in your own words.

### What went right

- **Writing the spec before the code.** Sprints 1–2 fixed every message,
  field, error code and FSM state before any code existed. Sprint 3's code
  could then be checked line by line against the spec, and Sprint 5's
  reconnection was mostly already designed (Sprint 2 had planned the held
  seat and the 60 s timer).
- **Robust framing from day one.** Newline-delimited compact JSON with a
  buffer per socket handled TCP fragmentation and coalescing correctly. The
  tests include a frame sent one byte at a time over a real socket. Under
  Sprint 5's packet loss, retransmissions and uneven reads caused no parsing
  errors.
- **The single-threaded server.** No locks, no races, and simultaneous
  moves are resolved by order of arrival. Debugging was simple because each
  logged FSM transition matches exactly one event.
- **The network deployment.** DHCP pools, the IOS DNS host record and NAT
  overload on R1 gave a working three-subnet lab. Clients reach the server
  by name, so the same command works in CML and (with `localhost`) on one
  computer.
- **Tests.** The unit and real-socket tests caught regressions whenever the
  code changed (for example, the reconnection changes in this sprint).

### What could be improved

- **A reconnection gap found late.** The Sprint 3 client sent `DISCONNECT`
  on Ctrl+C, so an "abrupt" Ctrl+C actually *forfeited* the game instead of
  testing reconnection. It was found and fixed in Sprint 5 (Ctrl+C now does
  an abortive RST close). A test of the real end-to-end flow (kill a client
  process and rejoin) earlier would have caught it.
- **Half-open connections.** Under packet loss, a client can vanish without
  a FIN or RST. The server originally relied on default TCP keepalive
  (about 2 hours), so a quick reconnect would have been refused with
  `NAME_TAKEN`. This is now handled with short keepalive timers and by
  letting the same alias from the same IP replace a stale socket. Ideally
  the protocol would have its own heartbeat (`PING`/`PONG`).
- **Identity is just an alias.** Anyone who knows a player's name (and, for
  a live seat, their IP) can take their seat. A random session token issued
  in `GAME_START` and required for rejoin would fix this.
- **Network configuration mistakes.** A one-character ACL typo
  (`0.0.0.225` instead of `0.0.0.255`) silently broke NAT for every host. It
  was diagnosed with wildcard-mask arithmetic. Checking `show ip nat
  translations` right after configuring would have found it sooner.
- **Single table, memory only.** The server runs one game at a time, and
  the state is lost if the server process restarts. Future work: multiple
  tables (one `BlackjackGame` per room) and saving state to disk.
- **The client's user experience under latency.** With 100–250 ms of delay
  plus retransmissions, a move can take a moment to show. The client could
  show "sent, waiting for server..." right away, or the protocol could
  include sequence numbers so the client shows which move a snapshot
  answers.
- **Alternatives considered.** A thread-per-client server with a
  `queue.Queue` into one game thread would also have avoided locks around
  the game state. `selectors` was chosen because it needs no queue hand-off
  and fits a turn-based game.

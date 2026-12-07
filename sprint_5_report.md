# Sprint 5 — Impairment & Reconnection Testing, Architecture & Retrospective

**Author:** Christopher Aidan Mills
**Course:** CS 457 — Computer Networks
**Sprint:** 5 — Link Degradation Testing, Stateful Reconnection & Final Submission

| Deliverable | File |
|---|---|
| This report (Part A + Part B) | `sprint_5_report.md` |
| Degraded-link capture | [`sprint_5_degraded_network.pcap`](sprint_5_degraded_network.pcap) |
| Video walkthrough | [`sprint_5_video_walkthrough.mp4`](sprint_5_video_walkthrough.mp4) (1080p30, H.264/AAC, 10 min) |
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
| Latency | **150 ms**, applied in each direction (required 100–250 ms) |
| Jitter | **20 ms** (required 20 ms) |
| Packet loss | **8 %** (required 5–10 %) |
| Bandwidth | 0 (unlimited) |

![CML link condition on cm-R1 G0/3 ↔ cm-Server: 150 ms latency, 20 ms jitter, 8 % loss](screenshots/sprint5_link_condition.png)

*Left: the impaired link is G0/3 ↔ `cm-Server` (the condition marker
is on that link), and the highlighted `cm-Client1` ↔ G0/1 link is where
the packet capture ran. Right: the Link Condition panel for `cm-server`
eth0 with the condition enabled.*

**Check that the impairment is active.** Ping from Client 1 to the server
(crossing R1 and the G0/3 link), with the link condition disabled and then
enabled:

| Disabled | Enabled (150 ms / 20 ms / 8 %) |
|---|---|
| ![ping, condition disabled](screenshots/sprint5_ping_disabled.png) | ![ping, condition enabled](screenshots/sprint5_ping_enabled.png) |

```text
# condition DISABLED
cm-Client1:~/CS457-BlackJack-mills# ping -c 5 192.168.20.100
64 bytes from 192.168.20.100: seq=0 ttl=63 time=5.243 ms
64 bytes from 192.168.20.100: seq=1 ttl=63 time=3.934 ms
64 bytes from 192.168.20.100: seq=2 ttl=63 time=3.682 ms
64 bytes from 192.168.20.100: seq=3 ttl=63 time=2.639 ms
64 bytes from 192.168.20.100: seq=4 ttl=63 time=3.949 ms
5 packets transmitted, 5 packets received, 0% packet loss
round-trip min/avg/max = 2.639/3.889/5.243 ms

# condition ENABLED
cm-Client1:~/CS457-BlackJack-mills# ping -c 5 192.168.20.100
64 bytes from 192.168.20.100: seq=0 ttl=63 time=296.970 ms
64 bytes from 192.168.20.100: seq=1 ttl=63 time=301.181 ms
64 bytes from 192.168.20.100: seq=2 ttl=63 time=319.108 ms
64 bytes from 192.168.20.100: seq=3 ttl=63 time=286.454 ms
64 bytes from 192.168.20.100: seq=4 ttl=63 time=328.713 ms
5 packets transmitted, 5 packets received, 0% packet loss
round-trip min/avg/max = 286.454/306.485/328.713 ms
```

- **Same path, much slower.** `ttl=63` in both runs (one hop through R1),
  but the average round trip rises from **3.9 ms to 306.5 ms**. That is the
  150 ms latency applied in each direction (2 × 150 = 300 ms) plus jitter,
  which spreads the replies across 286–329 ms. It matches the iRTT
  Wireshark measured on the game connection (306 ms, A.2).
- **No pings lost in this run.** A ping survives 8 % loss in both directions
  with probability 0.92² ≈ 85 %, so all 5 of 5 getting through happens about
  44 % of the time (0.85⁵). The loss is visible in the game capture instead:
  a lost SYN, two lost client moves and several lost server updates (A.2).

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

**File:** [`sprint_5_degraded_network.pcap`](sprint_5_degraded_network.pcap):
176 frames over 260.6 s, captured on Client 1's access link (`cm-Client1`
↔ R1 Gi0/1) while the impairment was active on the R1 ↔ server link. It
holds one complete game for Client 1 (alias **Chris**,
192.168.10.2:51346 ↔ 192.168.20.100:5457), in this order:

- the DNS lookup of `server.mills.edu` (frames 2–3)
- the TCP handshake (4–7)
- five rounds of play, including Client 2 (Kyle) dropping and resuming
  (frames 109 and 115)
- the server's `GAME_OVER` and FIN (171–174)

Frame numbers below match Wireshark's **No.** column. Display filter for
game traffic: `tcp.port == 5457`.

**Why capture on Client 1's link?** All of Client 1's game traffic also
crosses the impaired G0/3 link, so every effect of the impairment shows up
in this capture. From the client's side of the impaired link, the two
directions look different:

- **Server → client losses** show up as gaps: "Previous segment not
  captured", then the client's duplicate ACKs, then the server's
  retransmission.
- **Client → server losses** show up as the client's own retransmissions:
  the original segment passes the capture point and is then dropped on G0/3.

This vantage point also shows how the loss looks to a player's machine. The
DNS lookup is visible too, because R1 answers it on G0/1.

### Summary

| Measure | Value | Wireshark filter |
|---|---|---|
| Game TCP segments | 135 (59 carrying data: 28,612 B server→client, 1,239 B client→server) | `tcp.port == 5457` |
| **Retransmissions** | **7**: frames 5, 51, 80, 82, 125, 136, 149 | `tcp.analysis.retransmission` |
| **Out-of-order** | **1**: frame 138, the lost segment re-sent after two duplicate ACKs (see A.2.2) | `tcp.analysis.out_of_order` |
| **Duplicate ACKs** | **4**: frames 79, 135, 137, 150 | `tcp.analysis.duplicate_ack` |
| Lost segments (gap before a frame) | 2: frames 78, 134 ("Previous segment not captured") | `tcp.analysis.lost_segment` |
| Request → response time, no loss | 298–363 ms (median ≈ 328 ms), vs ~3 ms unimpaired (Sprint 4 ping) | `tcp.analysis.ack_rtt` |
| Request → response time, with a retransmission | ≈ 1.15 s (frames 50→52 and 124→127) | |
| TCP keepalive probes from the server | 11, every ~10.4 s of idle, all answered | `tcp.analysis.keep_alive` |

### A.2.1 TCP retransmissions (`tcp.analysis.retransmission`)

![Frame 51: MOVE HIT retransmitted after an 814 ms RTO](screenshots/sprint5_retransmissions_annotated.png)

*Frames 50–56. Frame 50 is the original `MOVE HIT`; Wireshark shows "DPLAY"
only because it guesses a protocol for the unregistered port 5457. Frame 51
is the retransmission, with Wireshark's computed RTO of 814.051 ms. The
payload pane shows the newline-terminated JSON frame. Wireshark uses
**relative** sequence numbers, and so does this report.*

| Frame | Direction | Retransmitted data | What happened |
|---|---|---|---|
| 5 | client → server | `SYN` | The first SYN (frame 4) was lost. With no SYN-ACK, the client re-sent it after **1.00 s**, Linux's initial retransmission timeout (RTO). This is a TCP timeout before the game even started. |
| 51 | client → server | `MOVE HIT` (90 B) | Frame 50 got no ACK, so it was re-sent after **814 ms** (the RTO). The server's `STATE_UPDATE` (frame 52) arrived **1,161 ms** after the player pressed `h`, instead of the usual ~330 ms. |
| 80 | server → client | `STATE_UPDATE` "Kyle bets 50" (Seq=11055, 557 B) | Dropped on the impaired link. The next segment (frame 78) arrived first, leaving a gap. Re-sent 322 ms later; see A.2.2. |
| 82 | server → client | same segment again | A **spurious** retransmission. The client's ACK for frame 80 (frame 81) was still crossing the ~150 ms link when the server's timer fired. Harmless: the receiver discards the duplicate. |
| 125 | client → server | `MOVE STAND` (92 B) | Frame 124 was lost. Re-sent after **617 ms**; the response (frame 127) came 1,150 ms after the original. |
| 136 | server → client | Seq=21625 (361 B) | Linux's **tail loss probe**: it re-sends the last segment to draw an ACK that reveals the hole (see A.2.2). |
| 138 | server → client | the lost Seq=20177 (1,448 B: "Dealer hits" + `ROUND_END`), labelled **`[TCP Out-Of-Order]`** | Re-sent by the server as soon as the second duplicate ACK (frame 137) reached it, **without waiting for the RTO**. That's a fast retransmit at the sender. Wireshark's labels follow from where it was captured: it only calls a segment a "fast retransmission" if it appears within 20 ms of the duplicate ACK, but here the round trip across the impaired link is ~290 ms. Because it arrived less than one handshake RTT (iRTT, 306 ms) after later data, Wireshark labels it out-of-order instead (A.2.2). |
| 149 | server → client | `STATE_UPDATE` "Cards dealt" (608 B) | Spurious: the ACK (frame 148) was delayed by the link latency. The client answers with duplicate ACK 150. |

### A.2.2 Duplicate ACKs and out-of-order delivery (`tcp.analysis.duplicate_ack`)

![Frames 133–139: lost segment, duplicate ACKs, recovery](screenshots/sprint5_dup_acks_annotated.png)

*Frames 131–140 (loss and recovery 2 below). The detail pane for frame 139
shows Wireshark's RTT for that ACK: 642.5 ms, against an iRTT of 306 ms.*

**Loss and recovery 1 (frames 76–81):**

1. Frame 76: the client ACKs everything up to byte **11055**.
2. The server's next segment, "Kyle bets 50" (Seq=11055), is **dropped** on
   the impaired link.
3. Frame 78, "Cards dealt" (Seq=**11612**), arrives first. Wireshark flags
   *Previous segment not captured* (out-of-order delivery). The client's TCP
   **holds it in its buffer** and does not pass it to `client.py`.
4. Frame 79: a **duplicate ACK**, still `Ack=11055`. The receiver is telling
   the server which byte is missing.
5. Frame 80: the server retransmits Seq=11055, filling the gap.
6. Frame 81: the ACK **jumps to 12222** (= 11055 + 557 + 610), acknowledging
   both segments at once. Only now does `client.py` receive them, **in the
   right order**: "Kyle bets 50", then "Cards dealt".

**Loss and recovery 2 (frames 133–139), shown in the screenshot:**

1. Frame 133: ACK up to **20177**.
2. A 1,448-byte segment (Seq=20177, holding "Dealer hits: 3H" + `ROUND_END`)
   is dropped.
3. Frame 134 (Seq=21625) arrives early: *Previous segment not captured*.
4. Frames 135 and 137: **Dup ACK 133#1 and 133#2** (`Ack=20177`), with SACK
   blocks (`SLE`/`SRE`) telling the server which later bytes the client
   already holds. Between them, frame 136 is the tail loss probe.
5. Frame 138: the missing Seq=20177 arrives **288 ms after the second
   duplicate ACK**, one trip across the impaired link. So the server
   re-sent it as soon as the duplicate ACK reached it, without waiting for
   an RTO. Wireshark labels it `[TCP Out-Of-Order]` (see the table in A.2.1).
6. Frame 139: the ACK jumps to **21986** (= 21625 + 361). The stream is
   whole again, and the round's result reaches both players intact.

Frame 150 is the receiver's duplicate ACK in response to the spurious
retransmission in frame 149 (it already had those bytes).

### A.2.3 Timeouts and round-trip delay

Wireshark's own measurements are in the two screenshots above:

- **iRTT 306.03 ms**, the handshake round trip
- **RTO 814.051 ms** for frame 51
- **RTT 642.5 ms** for the ACK in frame 139

The table adds the times between requests and responses:

| Exchange | Frames | Time |
|---|---|---|
| DNS query → answer (R1 answers locally, not over the impaired link) | 2 → 3 | 31 ms |
| `CONNECT` → `LOBBY_WAIT` | 8 → 10 | 298 ms |
| `BET` → `STATE_UPDATE` | 20 → 21 | 305 ms |
| `MOVE STAND` → `STATE_UPDATE` | 29 → 30 | 363 ms |
| `MOVE HIT` → `STATE_UPDATE`, request lost and retransmitted | 50 → 51 → 52 | 814 ms RTO, 1,161 ms total |
| `MOVE STAND` → `STATE_UPDATE`, request lost and retransmitted | 124 → 125 → 127 | 617 ms RTO, 1,150 ms total |
| SYN timeout | 4 → 5 | 1,004 ms |

- Every game exchange crosses the impaired link twice (request and
  response). The ~300–360 ms round trip therefore matches the configured
  150 ms in each direction plus up to 20 ms of jitter each way
  (2 × 150 = 300 ms minimum). Unimpaired, the same round trip is
  ~3 ms.
- The DNS answer (31 ms) is the control case: R1 is the DNS server, so the
  query never crosses the impaired Gi0/3 link. 31 ms is the same IOS
  response time measured in Sprint 4 (33 ms).
- A lost request costs one RTO (617–814 ms here; RTO = smoothed RTT +
  4 × variation, so it grows with the delay and jitter) before the
  retransmission, so the player waits ~1.15 s instead of ~0.33 s.
- The 11 **TCP keepalive** probes (frames 17, 38, 48, …) come from the
  server's keepalive settings (10 s idle). During quiet stretches, such as
  waiting for a player to bet, they confirm the client is still alive. A
  dead client would have been detected about 25 s after going silent.

### A.2.4 What this shows about the game

- **Nothing was lost, duplicated or reordered at the application level.**
  TCP held the out-of-order segments (frames 78 and 134) until the
  retransmissions filled the gaps, then delivered every `STATE_UPDATE`
  exactly once and in order. The spurious retransmissions (82, 149) were
  discarded by the receiver's TCP. The game finished all 5 rounds normally.
- **The framing works on the real wire.** Frame 94 is a full 1,448-byte
  segment holding two complete `STATE_UPDATE`s (*coalescing*) plus the start
  of a third that **ends mid-JSON**. Frame 96 carries the remaining 360
  bytes (*fragmentation*). `extract_frames()` keeps the partial bytes until
  the `\n` arrives, as specified in [`sprint_1_protocol.md`](sprint_1_protocol.md) §2.
- **The cost of loss is latency.** Because TCP delivers bytes in order, one
  lost segment delays every message behind it (head-of-line blocking).
  Players saw this as an occasional pause of about a second before the
  table redrew.
- **Reconnection under impairment.** While the link was impaired, Client 2
  (Kyle) was disconnected mid-round. Frame 109 is the server telling Chris
  "Kyle disconnected (ConnectionResetError). Waiting 60s...", and frame 115
  is the **`STATE_RESUME`** 14 s later ("Kyle reconnected after 14s. Game
  resumed"). Chris's own connection stayed up throughout (one SYN in the
  whole capture), and his next move (frame 124) continued the same round.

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

### A.3.1 Abrupt disconnection and rejoin: Client 2 (Kyle) console

![cm-Client2: Ctrl+C, rerun with the same alias, STATE_RESUME](screenshots/sprint5_client2_ctrlc_resume.png)

```text
 Last event: Cards dealt. Chris's turn
================================================================
 Waiting for Chris to play (PLAYER_1)...
^C
Ctrl+C: connection dropped (no DISCONNECT sent). Your seat is held for 60 s.
To rejoin with your saved state, run:
  python3 client.py -i server.mills.edu -p 5457 -n Kyle
cm-Client2:~/CS457-BlackJack-mills# python3 client.py -i server.mills.edu -p 5457 -n Kyle
Resolved server.mills.edu -> 192.168.20.100. Connecting to port 5457...
================================================================
                           GAME START
                    You are PLAYER_2 (Kyle)
                PLAYER_1: Chris   PLAYER_2: Kyle
         Start balance 500  |  5 rounds  |  bets 10-500
================================================================
Type 'help' for commands.

****************************************************************
                          STATE_RESUME
  RECONNECTED: your seat, cards, bet and balance are restored
****************************************************************
```

What Kyle's console shows:

- **The drop.** Ctrl+C closes the socket abruptly (TCP RST) **without**
  sending `DISCONNECT`, so it isn't a quit. The client prints the exact
  command to rejoin.
- **The rejoin.** The rerun resolves `server.mills.edu` through R1's DNS
  again. The server replies with `GAME_START`, which tells the new process
  its seat (`PLAYER_2`) and the table rules.
- **The resume.** `STATE_RESUME` restores the table. "Start balance 500" in
  the banner is the table rule. Kyle's actual balance (400) is in the
  restored table (A.3.3 and A.3.4).

### A.3.2 Server catches the exception and preserves state

![cm-Server log: disconnect, preserved state, STATE_RESUME](screenshots/sprint5_server_reconnect_annotated.png)

```text
16:46:20 [INFO] FSM DEALING -> PLAYER_TURN (PLAYER_1 to act)
16:46:20 [INFO] STATE_UPDATE [PLAYER_TURN r4] Cards dealt. Chris's turn
16:46:24 [WARNING] <Kyle@192.168.11.2:48898> connection lost abruptly: caught ConnectionResetError: [Errno 104] Connection reset by peer
16:46:24 [INFO] Closed connection <Kyle@192.168.11.2:48898>
16:46:24 [WARNING] Kyle (PLAYER_2) dropped: ConnectionResetError -> TEMPORARILY_DISCONNECTED, holding seat for 60s
16:46:24 [INFO] PRESERVED STATE: round 4/5, phase PLAYER_TURN, active PLAYER_1, dealer ['AC', '4D']
16:46:24 [INFO] PRESERVED STATE: PLAYER_1 Chris: balance 350, bet 50, cards ['QS', 'KH'] (value 20), status PLAYING, W/L/P 0/2/1 [connected]
16:46:24 [INFO] PRESERVED STATE: PLAYER_2 Kyle: balance 400, bet 50, cards ['4S', 'AD'] (value 15), status WAITING, W/L/P 1/2/0 [TEMPORARILY_DISCONNECTED]
16:46:24 [INFO] STATE_UPDATE [PLAYER_TURN r4] Kyle disconnected (ConnectionResetError). Waiting 60s for them to reconnect...
```

1. **Exception caught.** Kyle pressed Ctrl+C. His client closed with a TCP
   RST, so the server's `recv()` raised `ConnectionResetError`. The server
   caught it, closed only that socket, and kept running.
2. **Seat held.** Kyle is marked `TEMPORARILY_DISCONNECTED` for the 60 s
   grace period.
3. **State preserved.** The game state in memory is logged: round 4/5, Chris
   to act, the dealer's cards, both hands, bets, balances and win/loss
   records.
4. **Other player notified.** The `STATE_UPDATE` to Chris is frame 109 in the
   pcap.

### A.3.3 Client 1 (Chris) is notified, then sees the resume

![cm-Client1: Kyle TEMPORARILY DISCONNECTED, then STATE_RESUME](screenshots/sprint5_client1_disconnect_resume.png)

```text
> Chris (you)            PLAYER_1             value 20
   [Q♠] [K♥]                                  (drawn as ASCII-art cards)
   bet 50   balance 350   PLAYING
  Kyle                   PLAYER_2             value 15
   [4♠] [A♦]
   bet 50   balance 400   WAITING  ** TEMPORARILY DISCONNECTED (60s to rejoin) **
----------------------------------------------------------------
 Last event: Kyle disconnected (ConnectionResetError). Waiting 60s for them to reconnect...
================================================================
 >>> YOUR TURN: type 'hit' (h) or 'stand' (s)

****************************************************************
                          STATE_RESUME
                   Kyle RECONNECTED after 14s
****************************************************************
================================================================
 ROUND 4/5   PHASE: PLAYER_TURN
----------------------------------------------------------------
  DEALER                                      value ?
   [A♣] [░░]
```

- **Chris is told right away.** His screen shows Kyle's row marked
  `TEMPORARILY DISCONNECTED (60s to rejoin)`, the reason
  (`ConnectionResetError`), and the countdown. This is the same
  `STATE_UPDATE` as frame 109 of the pcap.
- **Chris keeps his turn.** It was Chris's turn, so he still sees
  `>>> YOUR TURN` while Kyle is away. As designed in Sprint 2, the game
  pauses only when it needs input from the *missing* player.
- **The resume.** When Kyle returns, Chris gets the `STATE_RESUME` banner
  ("Kyle RECONNECTED after 14s", frame 115) and the table is redrawn: still
  round 4/5, `PLAYER_TURN`, the dealer showing `A♣` with the hole card
  hidden.

### A.3.4 Reconnection: `STATE_RESUME` without state loss

From the same server log:

```text
16:46:34 [INFO] Accepted connection from 192.168.11.2:44448
16:46:37 [INFO] RECV CONNECT from <?@192.168.11.2:44448>
16:46:37 [INFO] Kyle rejoined as PLAYER_2 from 192.168.11.2:44448 after 13.7s; re-attached socket to the held session
16:46:37 [INFO] STATE_RESUME [PLAYER_TURN r4] Kyle reconnected after 14s. Game resumed
16:46:37 [INFO] PRESERVED STATE: round 4/5, phase PLAYER_TURN, active PLAYER_1, dealer ['AC', '4D']
16:46:37 [INFO] PRESERVED STATE: PLAYER_1 Chris: balance 350, bet 50, cards ['QS', 'KH'] (value 20), status PLAYING, W/L/P 0/2/1 [connected]
16:46:37 [INFO] PRESERVED STATE: PLAYER_2 Kyle: balance 400, bet 50, cards ['4S', 'AD'] (value 15), status WAITING, W/L/P 1/2/0 [connected]
16:46:55 [INFO] RECV MOVE from <Chris@192.168.10.2:51346>
```

The `STATE_RESUME` broadcast to Chris is frame 115 in the pcap.

Both clients received the `STATE_RESUME`. Kyle's banner is in A.3.1, and
Chris's banner and redrawn table are in A.3.3.

**Result: no state was lost.** The `PRESERVED STATE` lines after the
reconnect (16:46:37) are identical to the ones logged at the drop
(16:46:24):

- same round (4/5), phase (`PLAYER_TURN`) and active player (`PLAYER_1`)
- same dealer cards (`AC 4D`)
- same hands (`QS KH` / `4S AD`), bets (50/50), balances (350/400) and
  W/L/P records

Only Kyle's status changed, from `TEMPORARILY_DISCONNECTED` to
`connected`. Kyle came back after 13.7 s, inside the 60 s grace period. The
next message the server received was Chris's `MOVE` in the same round 4
turn, so the game continued exactly where it stopped.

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

Looking back, this project went smoothly, largely because of how the sprints were structured. Designing the protocol and state machine first, 
then the concurrency model, then the code, and finally the network meant each piece was planned before I built it, so I was never trying to 
solve everything at once. Blackjack also turned out to be a good choice for a final project. It was large enough to need a real protocol, input 
validation and turn enforcement, but small enough to finish, and because it is turn-based it fit the project's requirements naturally. On the 
technical side, using JSON for the message payloads made the client and server much easier to build and debug, since I could read every message 
directly in Wireshark. Using selectors on the server was also a good decision with only one thread handling both players. I never had to worry 
about two players changing the game at the same time. A thread on the client made sense too, because it has to listen for keyboard input and 
server messages at once. If I did the project again, I would change the game flow so that a single player can start a game and others can join 
or leave the table at any time, like a real casino table, instead of requiring exactly two players for a fixed number of rounds. Another improvement would be using a session token for reconnecting instead of just the player's name, so that someone who knows a player's name can't take over their seat. Overall, I'm happy with how the project turned out, and I learned a lot about network programming, how TCP behaves on an unreliable network, and concurrency in Python.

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

<p align="center">
  <img src="screenshots/cs457_blackjack_banner.png" alt="CS457 Blackjack: two-player Blackjack over TCP, JSON, client/server" width="100%">
</p>

# CS457-BlackJack-mills

Two-player networked Blackjack for CS 457 (Computer Networks). The server is
the dealer, and two TCP clients each play a seat. All three run as separate
nodes in a Cisco Modeling Labs (CML) network. The router `cm-R1` hands the
clients their addresses by DHCP and resolves the server's name,
`server.mills.edu`, by DNS.

**Author:** Christopher Aidan Mills

## Features

- **Custom protocol over TCP:** newline-delimited JSON with 10 message types,
  correct handling of split and merged TCP reads, and a 64 KiB frame limit.
- **Authoritative server:** a single-threaded `selectors` event loop runs the
  game state machine. It enforces turns, validates every bet and move, and
  sends both players the same snapshot of the table after every change.
- **Stateful reconnection:** if a client drops (Ctrl+C, crash, network
  loss), its seat, cards, bet and balance are held for 60 s. Rerunning the
  client with the same name re-attaches it, and both players get
  `STATE_RESUME`.
- **Terminal UI:** the table is drawn with ASCII-art cards, and each screen
  shows clear turn prompts, a reconnect countdown and a scoreboard.

## Requirements

- Python 3.10 or newer, standard library only (nothing to `pip install`)
- Linux, macOS or Windows. In CML, Alpine Linux needs
  `sudo apk add python3 git`.

## Quick start (one computer)

Open three terminals in the repository folder:

```bash
python3 server.py -p 5457                              # terminal 1
python3 client.py -i localhost -p 5457 -n Alice        # terminal 2
python3 client.py -i localhost -p 5457 -n Bob          # terminal 3
```

## Running in CML

```bash
# every node: get the code
sudo apk update && sudo apk add git python3 && sync
git clone https://github.com/chris-mills03/CS457-BlackJack-mills.git
cd CS457-BlackJack-mills

python3 server.py -p 5457                                  # cm-Server
python3 client.py -i server.mills.edu -p 5457 -n Alice     # cm-Client1
python3 client.py -i server.mills.edu -p 5457 -n Bob       # cm-Client2
```

The network setup (addressing, DHCP, DNS, NAT) is described in
[`sprint_4_network_report.md`](sprint_4_network_report.md).

## Gameplay in CML

![Blackjack running in CML: cm-Server log, cm-Client1 (Alice) and cm-Client2 (Bob)](screenshots/cml_blackjack_gameplay.png)

*The server (left) and both clients running on their CML nodes. The server
log shows each connection's address and the state machine moving through the
round. Each client draws the shared table with ASCII-art cards and prompts
whichever player's turn it is.*

## Command-line flags

| Program | Flag | Required | Meaning |
|---|---|---|---|
| `server.py` | `-h` | | Show help |
| `server.py` | `-p PORT` | yes | TCP port to listen on (binds to `0.0.0.0`) |
| `client.py` | `-h` | | Show help |
| `client.py` | `-i HOSTNAME` | yes | Server hostname, resolved by DNS (`socket.gethostbyname`). If the lookup fails, the client prints an error and exits with status 1 |
| `client.py` | `-p PORT` | yes | Server TCP port |
| `client.py` | `-n NAME` | no | Player name: 1–16 letters, digits or `_` (asked for if omitted). Use the same name to rejoin |

## Playing

| Type | Does |
|---|---|
| `50` or `bet 50` | Place a bet (BETTING phase, once per round) |
| `h` / `hit` | Take a card (your turn) |
| `s` / `stand` | End your turn |
| `help` | List the commands |
| `q` / `quit` | Leave the game. Sends `DISCONNECT`; the other player wins by forfeit |
| **Ctrl+C** | Drop the connection **without** quitting. The seat is held for 60 s; rerun with the same `-n` name to resume |

The game lasts 5 rounds. Each player starts with 500, and bets range from 10
to 500 (never more than your balance). Blackjack pays 3:2, and the dealer
hits until 17.

## Reconnecting after a drop

1. A client disconnects without sending `DISCONNECT`: Ctrl+C, a crash, a
   closed window, or the network failing.
2. The server catches it (`ConnectionResetError`, `BrokenPipeError`, EOF, or
   a keepalive timeout) and marks the player `TEMPORARILY_DISCONNECTED`. It
   keeps the whole game in memory, logs what it is holding, and tells the
   other player, with a countdown.
3. The player reruns `client.py` with the same name. The server re-attaches
   the new socket to the held seat and sends `STATE_RESUME` to both players.
   Play continues exactly where it stopped.
4. If the player doesn't come back within 60 s, they forfeit.

Details are in [`sprint_1_protocol.md`](sprint_1_protocol.md) §4.10 and §5.3.

## Tests

```bash
python3 -m unittest discover -s tests -v     # framing, FSM, reconnection, real sockets
python3 tools/demo_session.py -p 5460        # scripted two-player game, logs to demo/
```

## Repository layout

```text
.
├── server.py                     # game server: framing, FSM, selectors loop
├── client.py                     # terminal client: CLI, DNS, rendering, reconnect
├── tests/test_blackjack.py       # unit and socket tests (unittest)
├── tools/demo_session.py         # scripted 2-client game that saves console logs
├── demo/                         # Sprint 3 gameplay logs
├── sprint_0_sow.md               # Sprint 0: statement of work
├── sprint_1_protocol.md          # Sprint 1: application protocol
├── sprint_1_fsm.md               # Sprint 1: game state machine
├── sprint_2_concurrency.md       # Sprint 2: concurrency and game behavior
├── sprint_4_topology.yaml        # Sprint 4: CML topology export
├── sprint_4_dns_lookup.pcap      # Sprint 4: DNS capture
├── sprint_4_network_report.md    # Sprint 4: network verification report
├── sprint_4_configs/             # Sprint 4: day-0 configs for each CML node
├── sprint_5_report.md            # Sprint 5: impairment, reconnection, architecture
├── sprint_5_degraded_network.pcap   # Sprint 5: gameplay capture under link impairment
├── sprint_5_video_walkthrough.mp4   # Sprint 5: narrated video walkthrough
├── screenshots/                  # images used in the reports
└── ai_prompts.md                 # prompts used with AI coding tools
```

## Documentation by sprint

| Sprint | Document |
|---|---|
| 0 | [`sprint_0_sow.md`](sprint_0_sow.md): statement of work and scope |
| 1 | [`sprint_1_protocol.md`](sprint_1_protocol.md): message types, framing, errors, connection lifecycle |
| 1 | [`sprint_1_fsm.md`](sprint_1_fsm.md): server state machine and edge cases |
| 2 | [`sprint_2_concurrency.md`](sprint_2_concurrency.md): `selectors` event loop, turn enforcement, rejoin design |
| 3 | [`server.py`](server.py), [`client.py`](client.py), [`demo/`](demo/) |
| 4 | [`sprint_4_network_report.md`](sprint_4_network_report.md), [`sprint_4_topology.yaml`](sprint_4_topology.yaml) |
| 5 | [`sprint_5_report.md`](sprint_5_report.md): link impairment testing, reconnection, architecture and retrospective; [`sprint_5_degraded_network.pcap`](sprint_5_degraded_network.pcap), [`sprint_5_video_walkthrough.mp4`](sprint_5_video_walkthrough.mp4) |

# SanctuaryServer

[![License: GPL-2.0-or-later](https://img.shields.io/badge/license-GPL--2.0--or--later-blue)](LICENSE)
[![Go 1.24+](https://img.shields.io/badge/go-1.24%2B-00ADD8?logo=go&logoColor=white)](#build-and-test)

Private online-multiplayer servers for [SanctuaryPort](https://github.com/CaduGimenes/SanctuaryPort/releases),
the native PC port of *Diablo III: Reaper of Souls – Ultimate Evil Edition* (PS4).

SanctuaryPort is built around offline play. This repository is the server half of its
experimental online mode: two small Go services that stand in for the PlayStation Network and
Demonware backends the game expects. Together with SanctuaryPort's online runtime they provide
name-only login, friends and presence, invitations, encrypted Demonware lobbies, public
matchmaking and invite-based private games, seasons, leaderboards and NAT discovery. No Sony or
Blizzard service is contacted.

> [!IMPORTANT]
> **Server side only.** The client half — the runtime hooks and the launcher's Multiplayer page —
> lives in SanctuaryPort, not here. Both players need a SanctuaryPort build with online support,
> and each needs their own copy of the game. This repository contains no game files, product keys
> or artwork.

## Status

> [!NOTE]
> Online play is **experimental**. Private login, invitations and Demonware matchmaking have been
> exercised end-to-end against the US release (CUSA00242) with update 01.46, and co-op has been
> confirmed working. Seasons, leaderboards and challenge metadata are implemented but not every
> seasonal feature has been validated in-game. Expect rough edges.

Implemented:

- Name-only private PSN login and live sessions — no registration, password or Sony account
  required.
- NP Toolkit WebAPI: profiles, presence, friends, public/private sessions, opaque session data,
  owner migration and invitations with push notifications.
- Demonware title authentication with signed 128-byte tickets, protocol-210 encrypted lobbies and
  HKDF/AES/HMAC record protection.
- Matchmaking (Demonware service 21): create, update, delete and search rooms of up to four
  players, including derived level/quest/slot filters.
- Publisher files and seasons, Unix server time, persistent counters and mailbox metadata.
- Persistent leaderboards and compiled Challenge Rift metadata.
- STUN/NAT discovery for the game's own peer-to-peer transport.
- Matching2 rooms, signaling and relay (retained for compatibility; Diablo III uses Demonware for
  matchmaking and its own UDP transport for gameplay).

## Requirements

- **Server host:** Linux (native) or any host with Docker and Docker Compose v2. The host does
  not need the game, a GPU or a Sony account.
- **Players:** a SanctuaryPort build with online support and their own Diablo III (PS4) dump.
- **Network:** an IPv4 address and the ports below reachable by every player. Internet hosting
  needs port forwarding (or a tunnel if the host is behind CGNAT).
- **Source builds:** Go 1.24 or later. The only module dependency is protobuf.

No Sony credentials, PSN password, VPN, TAP device or TLS certificate are required.

By default login is name-only: anyone who can reach the master can join under an unused name.
That is convenient for a private group behind a firewall, but it is not authentication. For an
Internet-facing host, use password accounts (select `users` and create them with `-add-user`) and
restrict access to the ports you actually need.

## Components

| Binary | Module | Stands in for | Responsibilities |
| --- | --- | --- | --- |
| `d3master` | [`psn/`](psn/README.md) | PSN identity and NP Toolkit | Login, session tokens, profiles, presence, friends, sessions, invitations, Matching2 rooms/signaling/relay |
| `d3demonware` | [`demonware/`](demonware/README.md) | Demonware title backend | Title auth, encrypted lobby, matchmaking, seasons/publisher files, server time, counters, mailbox metadata, leaderboards, NAT discovery |

The two programs are independent Go modules and processes. `d3master` is the only source of live
player sessions; `d3demonware` resolves every title-authentication token against it. They can run
on one host or two.

## Quick start

### Docker Compose

From a checkout of this repository:

```bash
git clone https://github.com/liamwilliams93/SanctuaryServer.git
cd SanctuaryServer
cp .env.example .env
# Edit .env and set D3_PUBLIC_IP to the address players use (see below)
docker compose up -d --build
docker compose ps
```

Wait until both services report healthy, then point SanctuaryPort at the host. `psn` starts
first; `demonware` waits for its health check. To follow the logs:

```bash
docker compose logs -f psn demonware
```

`D3_PUBLIC_IP` is the IPv4 address that Demonware NAT discovery advertises to players. It must be
reachable from their machines:

| Where the players are | `D3_PUBLIC_IP` |
| --- | --- |
| Same PC as the server (local test only) | `127.0.0.1` |
| Same LAN | The server's LAN IPv4, e.g. `192.168.1.20` |
| Internet | The public IPv4, with the ports forwarded |

Compose builds one image containing both binaries and runs them as separate containers. The
published ports are the same defaults as a native install. See [Configuration](#configuration) for
the generated files and [Data and reset](#data-and-reset) for the volumes.

### Native binaries

With Go 1.24+ installed:

```bash
git clone https://github.com/liamwilliams93/SanctuaryServer.git
cd SanctuaryServer

(cd psn && go build -buildvcs=false -trimpath -o bin/d3master ./cmd/d3master)
(cd demonware && go build -buildvcs=false -trimpath -o bin/d3demonware ./cmd/d3demonware)
```

Start the PSN master first, in one terminal:

```bash
./psn/bin/d3master
```

Then the Demonware server, in another:

```bash
./demonware/bin/d3demonware
```

On first start each program writes a JSON config next to its executable
(`psn/bin/d3master.json` and `demonware/bin/d3demonware.json`). The Demonware server also seeds
its publisher files. For LAN or Internet hosting, set `public_ip` in `d3demonware.json` — or pass
`-public-ip` — to the address players use:

```bash
./demonware/bin/d3demonware -public-ip 203.0.113.10
```

If the two servers are on different machines, also set `master_url` in `d3demonware.json` to the
PSN master's reachable HTTP address (default `http://127.0.0.1:31315`) and allow that machine to
reach it.

## Ports

All listeners bind `0.0.0.0` by default.

| Default | Protocol | Server | Purpose |
| --- | --- | --- | --- |
| 31313 | TCP | `d3master` | PSN identity and login |
| 31314 | UDP | `d3master` | Matching2 signaling (not used by Diablo III matchmaking) |
| 31315 | TCP | `d3master` | NP Toolkit WebAPI and `/internal/identity` |
| 3478 | UDP | `d3master` | Matching2 relay (not Diablo III's peer transport) |
| 3074 | TCP | `d3demonware` | Encrypted Demonware lobby |
| 31316 | TCP | `d3demonware` | Title authentication (`/auth/`) and `/healthz` |
| 31317 | UDP | `d3demonware` | NAT discovery |
| 31318 | UDP | `d3demonware` | Alternate NAT discovery |

For online play, players need TCP 31313, 31315, 3074 and 31316, plus UDP 31317 and 31318. UDP
31314 and 3478 belong to the retained Matching2 path; the native game client does not use
Matching2 for matchmaking or peer transport, so they are usually unnecessary. Open or forward the
ports on the host firewall.

Every port is configurable. If you change one, change it in the launcher too. Keep the advertised
STUN ports equal on host and container, because the server sends the alternate port in its NAT
discovery response.

## Connecting SanctuaryPort

In SanctuaryPort's launcher, open **Multiplayer** and:

1. Enable **online multiplayer**.
2. Choose a **Multiplayer username**. Names are 3–16 ASCII letters, digits, `_` or `-`, start with
   a letter, and must be distinct among connected players.
3. Set **Master server URL / host** to the server's hostname or IPv4 address. Leave the default
   ports unless you changed them: Master TCP `31313`, PSN WebAPI `31315`, Demonware title-auth
   `31316`.
4. Set **Demonware server host** only if the Demonware services run on a different host; leave it
   blank when both servers share one host.
5. Leave TLS off unless you configured a certificate on the master. The default is plain TCP.

Both players must use the same game version. The field-by-field launcher description is in
[the online guide](docs/ONLINE.md#each-player).

## How it works

1. The game logs in to `d3master` with the player's chosen name. The master creates a live session
   and returns its token; the Toolkit WebAPI uses that token for profiles, friends, presence,
   sessions and invitations.
2. SanctuaryPort's runtime presents a private identity to `d3demonware` at `/auth/`. The Demonware
   server validates it, asks the master's `POST /internal/identity` for the live account and name,
   and returns signed 128-byte client and server tickets.
3. The game completes the encrypted lobby handshake (port 3074) and uses Demonware service 21 to
   search for, create, update and delete rooms of up to four players.
4. NAT discovery tells the game the server's reachable endpoint. Gameplay itself is peer-to-peer
   over the game's own UDP transport.
5. Seasons and publisher files, server time, counters, mailbox metadata and leaderboards are served
   by `d3demonware` and persisted under its state directory.

A live identity lookup is cached for one second, so a closed PSN session stops working at the
lobby almost immediately without an HTTP round trip on every task. Payloads, tickets, session
tokens and passwords are not logged.

Restarting `d3master` signs everyone out and drops rooms; leaderboards and counters persist. Saves
remain in each player's ordinary game profile.

## Configuration

Both servers use strict JSON. Existing files are never overwritten, unknown fields and invalid
values stop startup, and command-line flags override the file for that run only. Paths in the file
are resolved relative to the config file. `-config /path/file.json` selects another file and
creates it if missing.

Most installations only need these settings:

| File | Settings |
| --- | --- |
| `d3master.json` | `listen` (31313), `web_listen` (31315), `signaling_listen` (31314), `relay` (3478), `max_clients`, `max_rooms`. Optional: `users` for password accounts, `cert`/`key` for TLS, `plaintext`. |
| `d3demonware.json` | `lobby_listen` (3074), `auth_listen` (31316), `stun_listen`/`stun_alternate_listen` (31317/31318), `public_ip`, `master_url`, `max_clients`, `max_rooms`, `publisher_dir`, `state_dir`. |

Notes:

- `public_ip` is the address NAT discovery advertises. Empty selects a specific bind address or
  the first local non-loopback IPv4. A loopback address is only appropriate for a local test;
  hosts behind NAT must set the reachable public IPv4.
- `max_clients` and `max_rooms` default to 128 in each server.
- By default any name is accepted, with no account file. `users.json` is ignored unless selected
  with `-users`; `-add-user NAME` creates a password account using `D3_PASSWORD` and exits.
- Docker Compose passes `-public-ip "$D3_PUBLIC_IP"` and `-master-url http://psn:31315`, so those
  two values are controlled by `.env` in the Compose setup, not by the JSON file.
- Full settings and flag references: [`psn/README.md`](psn/README.md) and
  [`demonware/README.md`](demonware/README.md).

### Publisher files and state

On first start `d3demonware` seeds `publisher/` with `Config.txt`, `Seasons.txt`, `Blacklist.txt`
and `ChallengeRifts.txt` from embedded defaults. Existing edits are preserved and validated at
startup; `ChallengeRifts.txt` is compiled into the challenge metadata served to the game. Restart
the Demonware server after editing a publisher file.

`state_dir` holds versioned counter, mailbox and leaderboard JSON. It is created automatically.

In Docker these directories live in the named volumes mounted at `/data`. Inspect or edit them
with `docker compose cp`, for example:

```bash
docker compose cp demonware:/data/publisher/Config.txt ./Config.txt
# edit Config.txt
docker compose cp ./Config.txt demonware:/data/publisher/Config.txt
docker compose restart demonware
```

## Data and reset

Compose keeps configuration, publisher files and state in two named volumes
(`psn-data` and `demonware-data`). They survive `docker compose down`:

```bash
docker compose down            # stop; keep data
docker compose down -v         # stop and delete the volumes
```

Back up the volumes before deleting them if you care about leaderboards or counters. Native
installs keep the same data next to the binaries (`psn/bin/d3master.json`,
`demonware/bin/d3demonware.json`, `demonware/bin/publisher/`, `demonware/bin/state/`).

## Build and test

```bash
(cd psn && go test -race ./... && go vet ./...)
(cd demonware && go test -race ./... && go vet ./...)

# or build the container
docker build -t sanctuaryport-online:local .
```

The suites cover the wire protocols with native fixtures, encrypted lobby operations, matchmaking,
leaderboards, publisher files and HTTP endpoints. No game files are needed. The servers use two
independent modules, so each has its own `go.mod`; run the commands from the module directories.

## Current limitations

- **Experimental.** The protocol behavior is reconstructed from client analysis and local tests,
  not retail server emulation. Unsupported requests return an error.
- Only rooms created on this server are visible. A fresh server returns an empty public game list
  until someone creates a room.
- Rooms hold at most four players. Password/group rooms, persistent friend management, trophies
  and title user storage are not implemented.
- There is no Demonware gameplay relay. Peers rely on the game's own NAT traversal, so symmetric
  NAT or CGNAT may prevent a join; the Matching2 relay is not used by Diablo III.
- Some seasonal features are implemented but not fully validated in-game.
- Restarting the PSN master ends all sessions and rooms. Saves never leave the players' PCs.
- Online support must be present in the SanctuaryPort build. It is experimental and may not be in
  every release; check the release notes.
- Protocol work targets the US release (CUSA00242) with update 01.46. Other regions or game
  versions are untested.

## Troubleshooting

- **`demonware` is unhealthy or title auth returns 503** — `d3master` is not running, is not
  healthy, or its WebAPI is unreachable. Check `docker compose ps` and the `psn` logs. Start the
  master first.
- **The game reports the server is unavailable** — check the launcher's host and title-auth port,
  then `curl http://SERVER:31316/healthz`. If the server runs elsewhere, forward TCP 31316.
- **Public game search is empty** — expected on a new server. One player must create a game; both
  players must be on the same server.
- **Players cannot join each other** — verify `D3_PUBLIC_IP`/`public_ip` is the address players
  actually reach, that UDP 31317–31318 and TCP 3074 are open, and that both use the same game
  version. Symmetric NAT may still block peer traffic.
- **A name is rejected** — names must be 3–16 characters, start with a letter, and be unique among
  connected players.
- **A port is already in use** — change it in the JSON or `compose.yaml`, update the launcher, and
  keep the STUN host and container ports equal.

## Documentation

The [`docs/`](docs/) directory has the protocol investigations and the full online write-up.
[`docs/ONLINE.md`](docs/ONLINE.md) is carried over from the source port: its server sections
describe this repository's components, while its runtime and launcher sections describe
SanctuaryPort. Some older commands and paths predate the split into this repository.

| Document | Contents |
| --- | --- |
| [`psn/README.md`](psn/README.md) | PSN master configuration, HTTP endpoints and Matching2 |
| [`demonware/README.md`](demonware/README.md) | Demonware configuration, publisher/state layout and services |
| [`docs/ONLINE.md`](docs/ONLINE.md) | End-to-end online setup, ports, launcher fields and validation history |
| [`docs/DEMONWARE-AUTH.md`](docs/DEMONWARE-AUTH.md) | Title authentication and ticket format |
| [`docs/DEMONWARE-LOBBY.md`](docs/DEMONWARE-LOBBY.md) | Encrypted lobby handshake and record protection |
| [`docs/DEMONWARE-MATCHMAKING.md`](docs/DEMONWARE-MATCHMAKING.md) | Service 21 operations and search semantics |
| [`docs/DEMONWARE-PEER.md`](docs/DEMONWARE-PEER.md) | NAT discovery and peer bootstrap |
| [`docs/DEMONWARE-SERVICES.md`](docs/DEMONWARE-SERVICES.md) | Other Demonware services and their status |
| [`docs/DEMONWARE-LEADERBOARDS.md`](docs/DEMONWARE-LEADERBOARDS.md) | Leaderboard tasks, ranking and limits |
| [`docs/DEMONWARE-CHALLENGES.md`](docs/DEMONWARE-CHALLENGES.md) | Challenge Rift metadata |
| [`docs/SEASONS.md`](docs/SEASONS.md) | Publisher files and the season schedule |
| [`docs/LAN.md`](docs/LAN.md) | The port's offline LAN mode (client side; no server required) |
| [`proto/shadnet.proto`](proto/shadnet.proto) | Shared PSN/Matching2 protobuf schema |

## License

[GPL-2.0-or-later](LICENSE). The protocol bindings derive from the GPL-2.0+ shadNet/rpcsn schema
and the shadPS4 NP module. Third-party components keep their own licenses.

Diablo III, PlayStation and PS4 are trademarks of their respective owners. This project is not
affiliated with or endorsed by Blizzard Entertainment or Sony Interactive Entertainment, and it
does not include or distribute the game.

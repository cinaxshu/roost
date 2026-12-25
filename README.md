<p align="center">
  <img src="assets/icon.svg" width="88" alt="Roost logo">
</p>

<h1 align="center">Roost</h1>

<p align="center">
  One self-hosted panel for your servers, game servers and websites.<br>
  Install it once, connect as many servers as you like with a single command.
</p>

> [!IMPORTANT]
> **Coming soon.** Roost is in early development and the first release is on its way. It works in local virtual machines but has not run on production servers yet. Game servers are being built now, website deployment comes next. Do not rely on it for anything important.

## Why

Hosting websites and game servers usually means two panels with two logins, and a separate setup for every new machine. Roost aims to do both jobs in one place and to stay small: the panel is a single Go binary with SQLite, with no Node.js server, Postgres or Redis to run.

## Status

| Stage | What it brings | State |
|---|---|---|
| 1. Foundation | Installation, HTTPS, accounts, team, servers, resource monitoring | Works in local VMs, not tested on real servers yet |
| 2. Game servers | Organizations and projects, game recipes, live console, files, SFTP, backups | In progress |
| 3. Websites | Deploy from Git, domains, certificates, logs, rollback | Planned |
| 4. Databases and templates | Postgres, MySQL, Redis, Docker Compose, ready-made apps | Planned |
| 5. DNS and extras | Cloudflare and cPanel records, Discord notifications | Planned |

What stage 1 already does:

- **One command to add a server.** It installs Docker if needed and connects the machine. No ports, certificates or config files to edit by hand.
- **Live CPU, memory, disk and network** for every server, with a 24-hour history.
- **Team accounts** with invite links, admin and member roles, access per server and optional two-factor login.
- **Automatic HTTPS** through Let's Encrypt.
- **Daily backups of the panel's data**, and updates that roll back by themselves if the new version does not start.
- **Dark and light themes**, in English and Turkish.

## How it works

```
 Browser ──HTTPS──> ROOST  (the panel, installed once)
                      ▲       ▲       ▲
                      │  outgoing WebSocket connections
                    Perch   Perch   Perch
                   server  server  server
```

**Roost** is the panel. **Perch** is the agent on each server, a fork of [Pelican Wings](https://github.com/pelican/wings).

Perch connects to the panel, not the other way around, so it opens no management port. If the panel goes down, running containers keep running. Perch does not touch containers, networks or files it did not create.

## Install

The first release is coming soon. Until then, [build it from source](#build-from-source).

You need:

- Ubuntu 22.04, 24.04 or 26.04, or Debian 12 or 13, on a KVM or physical machine (amd64 or arm64). OpenVZ and LXC are not supported.
- A domain with an A record that points to the machine. With Cloudflare, set it to "DNS only".
- Ports 80 and 443 free and open.
- No Pelican, Pterodactyl or Dokploy on the same machine, because their ports and networks would clash.

Copy `bin/roost` to the server and run:

```bash
sudo ./roost install --domain panel.example.com
```

The installer checks everything before it changes anything, then prints a link for creating the first admin.

Build on the same kind of processor as the server (amd64 or arm64), because `make build` makes the panel for the machine it runs on.

### Add a server

Choose **Add server** in the panel and run the command it shows on the new machine. The command works once and expires after an hour.

### Maintain it

| Command | Where | What it does |
|---|---|---|
| `sudo roost update FILE` | Panel | Replaces the panel with a newer `roost` file |
| `sudo roost backup FILE` | Panel | Writes a backup you can store elsewhere |
| `sudo ./roost install --domain DOMAIN --restore FILE` | New machine | Moves the panel; the domain must stay the same |
| `sudo roost reset-admin EMAIL` | Panel | Creates a new password link and turns two-factor login off |
| `sudo perch update` | Server | Updates the agent to the panel's version |
| `sudo perch uninstall` | Server | Removes the agent and its data |

A backup file also contains the encryption key. Anyone who has it controls the panel, so keep it secret.

## Build from source

You need Go 1.27.5 or newer, Node.js 22.12 or newer, pnpm and Make.

```bash
make build
```

This creates `bin/roost`, a single file that carries the web app and Perch for amd64 and arm64.

## Development

| Command | What it does |
|---|---|
| `make dev` | Builds the panel and opens it on http://127.0.0.1:8088, with its data in `.dev/` |
| `make vm` | Starts a throwaway Ubuntu machine to connect to it (needs QEMU and KVM) |
| `make vm-stop` | Stops that machine and deletes its disk |
| `make test` | Runs the Go tests and the TypeScript check |
| `make test-install` | Tries installing, updating and moving a panel in three virtual machines (about 6 minutes, 3 GB of free memory) |

For live interface edits, keep `make dev` running and start `pnpm dev` in `web/`.

```
panel/    the panel (Go), with the web app built in
perch/    the agent (Go), changes to Wings are listed in perch/UPSTREAM.md
web/      the interface (React, TypeScript, Tailwind)
scripts/  local test machines
docs/     design documents, in Turkish
```

## License

Roost is licensed under [AGPL-3.0](LICENSE). Parts of it come from other projects and keep their own licenses: Perch is based on Pelican Wings (MIT), and some interface components are adapted from Dokploy (Apache-2.0) and shadcn/ui (MIT). See [licenses/README.md](licenses/README.md).

Roost is an independent project and is not affiliated with Pelican, Pterodactyl or Dokploy.

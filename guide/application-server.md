---
layout: guide
lang: en
ref: application-server
title: Application server
description: "Serving OpenES bases without a window: the application server and its folder."
section: running
order: 11
permalink: /guide/application-server/
---

`appcluster` serves the bases listed in its server folder, without a window. For each base it
starts its own application server (an `appserver` process), holds the one port every client comes
in by, and carries each client to a server of its base. Firebird and PostgreSQL bases can run side by
side. A fault in one base's server ends that process alone: the cluster starts it again, and the other
bases do not notice.

Started by hand, it logs to its console and runs until Ctrl+C or until its window is closed. It can also
run as a Windows service or under systemd. `appcluster-console` adds and removes the bases of a cluster;
`appcluster-tray` shows its servers and starts, stops or restarts them.

## Adding a base

1. Open `appcluster-console` on the cluster's machine. It finds the cluster by the server folder. If the
   cluster is not running, press **Start**; the first start writes `server.conf`.
2. Press **Add a base...** and enter the name clients will ask for, the kind of the base and where it lives.
   A Firebird base gets a folder of its own in the server folder unless you name another one. For PostgreSQL,
   enter the database server, the database, its user and the password.
3. For a new base, tick **create the base when there is none**. The PostgreSQL user then needs the right to
   create databases (`CREATEDB`).

The cluster opens the base before it keeps it. If the base does not open, the console says why and `server.conf`
stays as it was. A new base is empty: open it in the studio by its address and build or load an application there.
Removing a base from the cluster stops its servers and leaves its data alone.

A cluster can be managed from another machine too. It needs a certificate (below) and an administrator, whom you
add on the cluster's own machine, in the console or with `appcluster --set-administrator=<name>`. In the console on
the other machine, press **Add a cluster...** and enter its address and the administrator's name.

## The server folder

```
<server folder>/          by default: "server" beside appcluster
  server.conf             Host and Port; one group per base
  server.key              this installation's key, made at the first start
  administrators.conf     who may manage the cluster from another machine
  cluster.token           the control socket's key, while the cluster runs
  <Id>/                   one folder per base: its journal and infobase.conf
```

The console writes `server.conf`; it can be edited by hand as well.

```ini
Port=7373

[trade]
Kind=firebird
Path=C:\bases\trade

[stock]
Kind=postgresql
Server=localhost
Port=5432
Database=stock
User=oes
Processes=2
```

| Key | Meaning |
|---|---|
| `Host` (top level) | The address clients connect to; `127.0.0.1` if absent. Any address beyond this machine needs a certificate (below) |
| `Port` (top level) | The port clients connect to; 7373 if absent |
| `[name]` | One base. The name is what clients ask for |
| `Kind` | `firebird` or `postgresql` |
| `Path` | Firebird: the base's folder |
| `Server`, `Port`, `Database`, `User`, `Password` | PostgreSQL: the connection |
| `Processes` | How many servers serve this base side by side; 1 if absent |
| `Id` | Assigned at the first start and written back; leave it alone |

## Passwords

Passwords are sealed with the installation's key (AES-256-GCM); a password written as plain
text is refused. The console seals the password you enter. To seal one without it, type it at the keyboard:

```bash
appserver --set-password=stock
```

Keep `server.key` with `server.conf`: a sealed value does not open without it.

## Options

| Option | Meaning |
|---|---|
| `--dir=<folder>` | Another server folder |
| `--locale=<code>` | The language of console messages |
| `--install` / `--uninstall` | Make it a Windows service, or remove the service (as an administrator) |
| `--service` | Run as a service: under the Windows service manager, or from a systemd unit |
| `--set-administrator=<name>` | Add an administrator of the cluster, or change the password of one |

## Rules

- Only the servers connect to PostgreSQL. The studio and the workspace connect to the cluster, and the
  database's address, user and password stay in `server.conf`.
- A server has no account in the base it serves. The list of active users shows people, jobs and requests, and
  not the server.
- Servers and file-base programs do not share a base. Servers share a base with each other, and
  programs that open a file base share it with each other, but a server is refused a base a
  file-base program holds, and the reverse.
- A server that falls is started again a second later. If it keeps falling soon after starting, the pause before
  the next start grows.
  Its sessions are lost with it; a client logs in again.
- Several servers on one base share its sessions, record locks and job claims through the base,
  so a scheduled job runs once across them.
- `backend.conf` beside the program sets the process's limits (`Connections` by default, and
  `MemoryLimit` in megabytes), and a base's `infobase.conf` sets its own `Connections`.
- With a certificate in `backend.conf` (`Certificate`, `PrivateKey`) the port speaks TLS;
  without one it listens on this machine only, and an address beyond it is refused at the start.

## Clients

Clients connect to `oes://<host>[:port]/<base>` (`oess://` over TLS), over WebSocket or over HTTP
with JSON. The protocol is described in
[client-protocol.md](https://github.com/open-enterprise-solutions/enterprise/blob/develop/docs/public/client-protocol.md),
the cluster in
[application-cluster.md](https://github.com/open-enterprise-solutions/enterprise/blob/develop/docs/public/application-cluster.md).

# Flood for TerraMaster TOS 7

## Overview

Flood is a modern web interface for torrent clients. It connects to rTorrent, qBittorrent or Transmission (Deluge support is experimental) and lets you add, sort, filter and monitor transfers from any browser, with a clean and responsive layout.

Flood 是一款现代化的下载客户端网页界面。它可以连接 rTorrent、qBittorrent 或 Transmission（对 Deluge 的支持为实验性），在浏览器里添加、排序、筛选和监控下载任务，界面简洁，支持手机访问。

This repository holds the TOS 7 App Center package (Docker application) of [Flood](https://flood.js.org): App ID `yyy-flood`, package version 4.17.0, for x86_64 and aarch64.

## Features

- One interface for rTorrent, qBittorrent, Transmission and (experimental) Deluge
- Add transfers by file, magnet link or URL; filter by status, tag and tracker; sort and search
- Per-transfer details: files, peers, trackers and media info; speed limits
- Multiple users, each connected to their own download client
- Responsive layout for phones and many interface languages

## Installation

1. Requirements: TOS 7.0 or later on an x86_64 or aarch64 TNAS. Docker Engine is required; the App Center installs it automatically as a dependency.
2. Install **Flood** from the TOS App Center.
3. Initial configuration: The first page asks you to create a user and choose the client to connect to. For qBittorrent or Transmission on the same NAS, use the NAS IP address and the web/RPC port of that client together with its user name and password.

首次打开会要求创建用户并选择要连接的下载客户端。如果 qBittorrent 或 Transmission 装在同一台 NAS 上，填写 NAS 的 IP 地址、该客户端的网页或 RPC 端口，以及它的用户名和密码。

## Usage

1. Access URL: `http://<your-nas-ip>:13080` (the App Center icon opens it in a new browser tab).
2. Default credentials: none preset. The first visit asks you to create the user account and to enter the connection details of the download client.
3. Key settings: see [Configuration](#configuration).

## Permissions

| Permission | Rationale |
|---|---|
| Network: port 13080/tcp | Serves the web UI to browsers on the local network |
| File system: `/Volume1/DockerAppData/yyy-flood/data` | users, settings and history (mounted at `/data` in the container) |
| User: `yyy-flood` (system user) | Isolated service execution; inside the container the app runs as the non-root UID:GID `1001:1001`, with no privileged mode, no host network and no added capabilities |
| Shared Folder: None | Docker application: no TNAS shared folder is created or mounted; all data stays in its own data folder |

## Configuration

| Setting | Value | Notes |
|---|---|---|
| Time zone | `TZ=${TZ:-Asia/Shanghai}` | Uses the TZ value when the environment provides one, otherwise Asia/Shanghai |
| Web port | `13080` | Fixed by the package; the App Center icon opens it in a new browser tab |
| Data location | `/Volume1/DockerAppData/yyy-flood/` | Kept when the app is uninstalled, unless "delete data" is selected |
| Container image | `jesec/flood:4.17.0` | Official upstream image on Docker Hub, pinned tag |

## Ports

| Port | Protocol | Purpose |
|---|---|---|
| 13080 | TCP | Web UI (HTTP) |

## Runtime files

Everything the application writes on the NAS stays inside its own data folder. The table lists every file and directory it creates there.

| Path (relative to `/Volume1/DockerAppData/yyy-flood/` unless noted) | Purpose | Format | Created When | Growth Bound / Rotation | Lifecycle |
|---|---|---|---|---|---|
| `data/db/users.db` | Flood user accounts and their client connection settings | NeDB file (JSON lines) | On first start | A few KB | Persistent — contains the credentials of your download client |
| `data/db/<user id>/` | Per-user settings, transfer history and notifications | NeDB files | When a user is created | History is kept in fixed time windows by the application; stays in the low MB range | Persistent — survives restart and reinstall |
| `data/flood.secret` | Random secret used to sign login tokens | Text | On first start | 72 bytes | Persistent — keep it private |
| `data/temp/` | Working directory for uploaded torrent files | Binary | On first start; files on demand | Files are removed by the application after use | Temporary |

Files written inside the container outside these mounts (for example under its own `/tmp`) are discarded when the container is removed. Nothing is written to the NAS outside `/Volume1/DockerAppData/yyy-flood/`.

## Package and verification

```
package/x86_64/     the four files of the x86_64 package
package/aarch64/    the four files of the aarch64 package
```

Each package is a `.tar.gz` with exactly four files: `config.ini`, `yyy-flood.lang`, `yyy-flood.svg`, `docker-compose.yml`.
The archives are attached to the [Releases](https://github.com/yxh-123666/tos7-flood/releases). Before a release, both are checked with the official TOSAppSelfTestingTool and installed the way the App Center does it (pull, down, create, start) on x86_64 and on aarch64 (aarch64 through QEMU emulation): the container must report healthy, the web UI must load in a browser over plain HTTP, and the app must keep its data across a restart and a reinstall.

## Support

- Issue tracker for this package (installation, start-up, ports, data folders): https://github.com/yxh-123666/tos7-flood/issues
- Documentation of Flood: https://github.com/jesec/flood
- Upstream project: https://github.com/jesec/flood

## Changelog

### v4.17.0 (2026-12-09)

- Initial release for TOS 7: Flood 4.17.0, x86_64 and aarch64.

## License

The packaging files in this repository are released under the MIT license (see `LICENSE`). Flood itself is pulled from the upstream container image and stays under its own license, GPL-3.0; the full text is in `UPSTREAM-LICENSE`. This package is not affiliated with or endorsed by the upstream project. Names and logos belong to their owners; the icon is original artwork made for this package.

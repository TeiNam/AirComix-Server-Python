<div align="center">

<img src="https://raw.githubusercontent.com/TeiNam/AirComix-Server-Python/main/images/aircomix.jpg" alt="AirComix mascot, a cat reading on a tablet in front of an open comic book" width="180">

# AirComix Server Python

**Read the comics on your NAS or PC in the AirComix iOS app**

[![Tests](https://github.com/TeiNam/AirComix-Server-Python/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/TeiNam/AirComix-Server-Python/actions/workflows/test.yml)
[![Release](https://img.shields.io/github/v/release/TeiNam/AirComix-Server-Python)](https://github.com/TeiNam/AirComix-Server-Python/releases)
[![Docker Pulls](https://img.shields.io/docker/pulls/teinam/aircomix-server)](https://hub.docker.com/r/teinam/aircomix-server)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue)](https://github.com/TeiNam/AirComix-Server-Python/blob/main/LICENSE)

![Python](https://img.shields.io/badge/Python-3.14+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.168-009688?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/teinam)

[Quick Start](#quick-start) · [Settings](#settings) · [Docs](#docs) · [Docker Hub](https://hub.docker.com/r/teinam/aircomix-server) · [AirComix app](https://apps.apple.com/app/id367784473)

**English** · [한국어](https://github.com/TeiNam/AirComix-Server-Python/blob/main/README.ko.md) · [日本語](https://github.com/TeiNam/AirComix-Server-Python/blob/main/README.ja.md)

</div>

AirComix Server Python shares a folder of comics with the [AirComix](https://apps.apple.com/app/id367784473) app on your iPhone or iPad.
It is for people who keep their collection on a NAS or home computer and do not want to copy it to the device.
It speaks the same protocol as the PHP comix-server, so the app needs no changes.

## Why use it

- **Keep comics where they are.** AirComix browses your folders and asks the server for each page as you read.
- **No unpacking.** ZIP, CBZ, RAR and CBR files open like folders. The Docker image includes the RAR tool.
- **Readable Korean file names.** CP949 and EUC-KR names inside old ZIP files are decoded by default. Other encodings, such as Shift_JIS, take one setting.
- **Covers in the list.** An archive shows its first page, and a folder shows the cover of its first archive. Covers are cached.
- **Your files stay untouched.** Quick Start mounts the comics folder read-only and keeps the cache in a separate volume.
- **Intel, AMD and ARM.** Images are published for `linux/amd64` and `linux/arm64`.

## Quick Start

You need Docker. Replace `/path/to/your/comics` with your comics folder.

```bash
docker run -d \
  --name aircomix-server \
  -p 31257:31257 \
  -v /path/to/your/comics:/comix:ro \
  -v aircomix-cache:/app/cache \
  --restart unless-stopped \
  teinam/aircomix-server:1
```

Check that it is running:

```bash
curl http://localhost:31257/health
```

```text
status=healthy
service=comix-server
```

Then open AirComix, add an AirComix Server, and enter the IP address of this computer and port `31257`. Your folders appear in the app.

The container reads files as UID 1000. If the list is empty, check that this user can read the folder.

<details>
<summary>Docker Compose</summary>

Save this as `compose.yml` and run `docker compose up -d`.

```yaml
services:
  aircomix-server:
    image: teinam/aircomix-server:1
    ports:
      - "31257:31257"
    volumes:
      - /path/to/your/comics:/comix:ro
      - aircomix-cache:/app/cache
    restart: unless-stopped

volumes:
  aircomix-cache:
```

</details>

On a Synology NAS, follow the [Container Manager guide](https://github.com/TeiNam/AirComix-Server-Python/blob/main/deployment/synology/README.md) (Korean).

> [!WARNING]
> There is no password by default, and traffic is plain HTTP. Use it on your home network. To reach it from outside, set a password and put it behind a VPN or an HTTPS reverse proxy.

## How it works

<img src="https://raw.githubusercontent.com/TeiNam/AirComix-Server-Python/main/docs/assets/workflow.en.svg" alt="You put comics in a folder, start the server and connect AirComix. The server checks the password if one is set, then sends the list and covers. You pick a comic, the server pulls that one page out of the archive, and the app shows it. Reading the next page repeats the last steps. A wrong password sends you back to the connection step." width="800">

Folder covers come from the first archive inside, so a folder with only loose images has no cover.

## Settings

Set these as environment variables. To turn on a password, add two lines before the image name:

```bash
  -e COMIX_ENABLE_AUTH=true \
  -e COMIX_AUTH_PASSWORD='your-password' \
```

| Variable | Default | What it does |
|---|---|---|
| `COMIX_ENABLE_AUTH` | `false` | Asks for a password. Five wrong tries block that address for 60 seconds |
| `COMIX_AUTH_PASSWORD` | none | The password, at least 6 characters. The user name is ignored |
| `COMIX_SOURCE_ENCODING` | `EUC-KR` | Encoding to try first for names in old ZIP files. Use `shift_jis` for Japanese archives |
| `COMIX_IMAGE_EXTENSIONS` | `["jpg", "jpeg", "gif", "png", "tif", "tiff", "bmp"]` | Image types to show. Add `"webp"` if you need WebP |
| `COMIX_MAX_FILE_SIZE` | `104857600` | Largest file to send, in bytes. The limit is 1 GB |
| `COMIX_LOG_LEVEL` | `INFO` | Log detail |

Lists must be JSON arrays. The server does not start with a comma-separated list.

## Docs

These documents are in Korean.

| Document | Contents |
|---|---|
| [Settings](https://github.com/TeiNam/AirComix-Server-Python/blob/main/docs/CONFIGURATION.md) | All environment variables |
| [Docker](https://github.com/TeiNam/AirComix-Server-Python/blob/main/docs/DOCKER.md) | Image tags, GHCR and building from source |
| [API](https://github.com/TeiNam/AirComix-Server-Python/blob/main/docs/API.md) | Endpoints and responses |
| [Production](https://github.com/TeiNam/AirComix-Server-Python/blob/main/docs/PRODUCTION.md) | Running without Docker, with systemd and Nginx |
| [Troubleshooting](https://github.com/TeiNam/AirComix-Server-Python/blob/main/docs/TROUBLESHOOTING.md) | Common problems |
| [Development](https://github.com/TeiNam/AirComix-Server-Python/blob/main/DEVELOPMENT.md) | Local setup, tests and releases |

## Contributing

Report bugs and ideas in [Issues](https://github.com/TeiNam/AirComix-Server-Python/issues). For code changes, see the [development guide](https://github.com/TeiNam/AirComix-Server-Python/blob/main/DEVELOPMENT.md) and open a pull request.

## License

[GPL-3.0-only](https://github.com/TeiNam/AirComix-Server-Python/blob/main/LICENSE). Copyright (C) 2025-2026 TeiNam

This project is a Python port and extension of [song31/comix-server](https://github.com/song31/comix-server), a PHP server released under GPLv3.

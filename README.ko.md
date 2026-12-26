<div align="center">

<img src="https://raw.githubusercontent.com/TeiNam/AirComix-Server-Python/main/images/aircomix.jpg" alt="펼친 만화책 앞에서 태블릿을 보는 고양이, AirComix 마스코트" width="180">

# AirComix Server Python

**NAS나 PC에 있는 만화를 AirComix iOS 앱에서 바로 읽는다**

[![Tests](https://github.com/TeiNam/AirComix-Server-Python/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/TeiNam/AirComix-Server-Python/actions/workflows/test.yml)
[![Release](https://img.shields.io/github/v/release/TeiNam/AirComix-Server-Python)](https://github.com/TeiNam/AirComix-Server-Python/releases)
[![Docker Pulls](https://img.shields.io/docker/pulls/teinam/aircomix-server)](https://hub.docker.com/r/teinam/aircomix-server)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue)](https://github.com/TeiNam/AirComix-Server-Python/blob/main/LICENSE)

![Python](https://img.shields.io/badge/Python-3.14+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.168-009688?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/teinam)

[Quick Start](#quick-start) · [설정](#설정) · [문서](#문서) · [Docker Hub](https://hub.docker.com/r/teinam/aircomix-server) · [AirComix 앱](https://apps.apple.com/app/id367784473)

[English](https://github.com/TeiNam/AirComix-Server-Python/blob/main/README.md) · **한국어** · [日本語](https://github.com/TeiNam/AirComix-Server-Python/blob/main/README.ja.md)

</div>

AirComix Server Python은 만화 폴더를 iPhone·iPad의 [AirComix](https://apps.apple.com/app/id367784473) 앱에 공유하는 서버다.
만화를 NAS나 집 컴퓨터에 모아 두고, 기기에 일일이 복사하고 싶지 않은 사람을 위해 만들었다.
PHP 판 comix-server와 같은 프로토콜을 쓰므로 앱은 그대로 쓰면 된다.

## 무엇이 좋은가

- **만화를 옮기지 않는다.** AirComix가 서버의 폴더를 탐색하고, 읽는 쪽만 그때그때 받아 온다.
- **압축을 풀지 않는다.** ZIP, CBZ, RAR, CBR을 폴더처럼 연다. RAR 도구는 Docker 이미지에 들어 있다.
- **한글 파일명이 깨지지 않는다.** 오래된 ZIP 안의 CP949·EUC-KR 이름을 기본으로 복원한다. Shift_JIS 같은 다른 인코딩은 설정 하나로 바꾼다.
- **목록에서 표지가 보인다.** 압축 파일은 첫 쪽을, 폴더는 첫 번째 압축 파일의 표지를 보여 준다. 만든 표지는 캐시한다.
- **원본을 건드리지 않는다.** Quick Start는 만화 폴더를 읽기 전용으로 마운트하고 캐시는 별도 볼륨에 둔다.
- **Intel·AMD·ARM에서 돌아간다.** `linux/amd64`와 `linux/arm64` 이미지를 배포한다.

## Quick Start

Docker가 필요하다. `/path/to/your/comics`를 만화 폴더 경로로 바꾼다.

```bash
docker run -d \
  --name aircomix-server \
  -p 31257:31257 \
  -v /path/to/your/comics:/comix:ro \
  -v aircomix-cache:/app/cache \
  --restart unless-stopped \
  teinam/aircomix-server:1
```

잘 떴는지 확인한다.

```bash
curl http://localhost:31257/health
```

```text
status=healthy
service=comix-server
```

이제 AirComix 앱에서 AirComix Server를 추가하고 이 컴퓨터의 IP 주소와 포트 `31257`을 입력한다. 앱에 만화 폴더가 나타난다.

컨테이너는 UID 1000으로 파일을 읽는다. 목록이 비어 있으면 이 사용자가 폴더를 읽을 수 있는지 확인한다.

<details>
<summary>Docker Compose</summary>

`compose.yml`로 저장하고 `docker compose up -d`를 실행한다.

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

시놀로지 NAS에서는 [Container Manager 안내](https://github.com/TeiNam/AirComix-Server-Python/blob/main/deployment/synology/README.md)를 따른다.

> [!WARNING]
> 기본값은 비밀번호가 없고, 통신은 암호화하지 않은 HTTP다. 집 안 네트워크에서 쓴다. 밖에서 접속하려면 비밀번호를 켜고 VPN이나 HTTPS 리버스 프록시 뒤에 둔다.

## 동작 흐름

<img src="https://raw.githubusercontent.com/TeiNam/AirComix-Server-Python/main/docs/assets/workflow.ko.svg" alt="만화를 폴더에 넣고 서버를 실행한 뒤 AirComix를 연결한다. 서버는 비밀번호를 켰으면 확인하고 목록과 표지를 보낸다. 만화를 고르면 압축 파일에서 그 쪽만 꺼내 앱에 보여 주고, 다음 쪽을 넘기면 같은 과정을 되풀이한다. 비밀번호가 틀리면 연결 단계로 돌아간다." width="800">

폴더 표지는 그 안의 첫 번째 압축 파일에서 가져온다. 낱장 이미지만 있는 폴더에는 표지가 없다.

## 설정

환경 변수로 설정한다. 비밀번호를 켜려면 이미지 이름 앞에 두 줄을 넣는다.

```bash
  -e COMIX_ENABLE_AUTH=true \
  -e COMIX_AUTH_PASSWORD='your-password' \
```

| 변수 | 기본값 | 설명 |
|---|---|---|
| `COMIX_ENABLE_AUTH` | `false` | 비밀번호를 요구한다. 다섯 번 틀리면 그 주소를 60초 동안 막는다 |
| `COMIX_AUTH_PASSWORD` | 없음 | 비밀번호, 6자 이상. 사용자 이름은 확인하지 않는다 |
| `COMIX_SOURCE_ENCODING` | `EUC-KR` | 오래된 ZIP의 파일명에 먼저 시도할 인코딩. 일본어 압축 파일이면 `shift_jis` |
| `COMIX_IMAGE_EXTENSIONS` | `["jpg", "jpeg", "gif", "png", "tif", "tiff", "bmp"]` | 보여 줄 이미지 형식. WebP가 필요하면 `"webp"`를 더한다 |
| `COMIX_MAX_FILE_SIZE` | `104857600` | 보낼 수 있는 가장 큰 파일(바이트). 최대 1GB |
| `COMIX_LOG_LEVEL` | `INFO` | 로그 수준 |

목록 값은 JSON 배열로 쓴다. 쉼표로만 구분하면 서버가 뜨지 않는다.

## 문서

| 문서 | 내용 |
|---|---|
| [설정](https://github.com/TeiNam/AirComix-Server-Python/blob/main/docs/CONFIGURATION.md) | 전체 환경 변수 |
| [Docker](https://github.com/TeiNam/AirComix-Server-Python/blob/main/docs/DOCKER.md) | 이미지 태그, GHCR, 소스에서 빌드 |
| [API](https://github.com/TeiNam/AirComix-Server-Python/blob/main/docs/API.md) | 엔드포인트와 응답 |
| [프로덕션](https://github.com/TeiNam/AirComix-Server-Python/blob/main/docs/PRODUCTION.md) | Docker 없이 systemd와 Nginx로 운영 |
| [문제 해결](https://github.com/TeiNam/AirComix-Server-Python/blob/main/docs/TROUBLESHOOTING.md) | 자주 겪는 문제 |
| [개발](https://github.com/TeiNam/AirComix-Server-Python/blob/main/DEVELOPMENT.md) | 로컬 환경, 테스트, 릴리스 |

## 기여

버그와 제안은 [Issues](https://github.com/TeiNam/AirComix-Server-Python/issues)에 남긴다. 코드를 고치려면 [개발 가이드](https://github.com/TeiNam/AirComix-Server-Python/blob/main/DEVELOPMENT.md)를 보고 풀 리퀘스트를 연다.

## 라이선스

[GPL-3.0-only](https://github.com/TeiNam/AirComix-Server-Python/blob/main/LICENSE). Copyright (C) 2025-2026 TeiNam

GPLv3로 배포된 PHP 서버 [song31/comix-server](https://github.com/song31/comix-server)를 Python으로 옮기고 기능을 넓힌 프로젝트다.

<div align="center">

<img src="https://raw.githubusercontent.com/TeiNam/AirComix-Server-Python/main/images/aircomix.jpg" alt="開いた漫画の前でタブレットを見る猫、AirComix のマスコット" width="180">

# AirComix Server Python

**NAS や PC にある漫画を AirComix iOS アプリでそのまま読む**

[![Tests](https://github.com/TeiNam/AirComix-Server-Python/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/TeiNam/AirComix-Server-Python/actions/workflows/test.yml)
[![Release](https://img.shields.io/github/v/release/TeiNam/AirComix-Server-Python)](https://github.com/TeiNam/AirComix-Server-Python/releases)
[![Docker Pulls](https://img.shields.io/docker/pulls/teinam/aircomix-server)](https://hub.docker.com/r/teinam/aircomix-server)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue)](https://github.com/TeiNam/AirComix-Server-Python/blob/main/LICENSE)

![Python](https://img.shields.io/badge/Python-3.14+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.168-009688?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/teinam)

[Quick Start](#quick-start) · [設定](#設定) · [ドキュメント](#ドキュメント) · [Docker Hub](https://hub.docker.com/r/teinam/aircomix-server) · [AirComix アプリ](https://apps.apple.com/app/id367784473)

[English](https://github.com/TeiNam/AirComix-Server-Python/blob/main/README.md) · [한국어](https://github.com/TeiNam/AirComix-Server-Python/blob/main/README.ko.md) · **日本語**

</div>

AirComix Server Python は、漫画フォルダーを iPhone や iPad の [AirComix](https://apps.apple.com/app/id367784473) アプリに共有するサーバーです。
漫画を NAS や自宅の PC にまとめていて、端末へコピーしたくない人に向いています。
PHP 版 comix-server と同じプロトコルを使うため、アプリはそのまま使えます。

## 特長

- **漫画を移さない。** AirComix がサーバーのフォルダーをたどり、読むページだけをその都度受け取ります。
- **展開しない。** ZIP、CBZ、RAR、CBR をフォルダーのように開けます。RAR 用のツールは Docker イメージに入っています。
- **韓国語のファイル名が化けない。** 古い ZIP 内の CP949・EUC-KR の名前を標準で復元します。Shift_JIS など他の文字コードは設定ひとつで切り替えます。
- **一覧に表紙が出る。** 圧縮ファイルは最初のページを、フォルダーは最初の圧縮ファイルの表紙を表示します。作った表紙はキャッシュします。
- **元のファイルに触れない。** Quick Start では漫画フォルダーを読み取り専用でマウントし、キャッシュは別のボリュームに置きます。
- **Intel・AMD・ARM で動く。** `linux/amd64` と `linux/arm64` のイメージを配布しています。

## Quick Start

Docker が必要です。`/path/to/your/comics` を漫画フォルダーのパスに置き換えてください。

```bash
docker run -d \
  --name aircomix-server \
  -p 31257:31257 \
  -v /path/to/your/comics:/comix:ro \
  -v aircomix-cache:/app/cache \
  --restart unless-stopped \
  teinam/aircomix-server:1
```

起動を確認します。

```bash
curl http://localhost:31257/health
```

```text
status=healthy
service=comix-server
```

次に AirComix アプリで AirComix Server を追加し、この PC の IP アドレスとポート `31257` を入力します。アプリに漫画フォルダーが表示されます。

コンテナは UID 1000 でファイルを読みます。一覧が空のときは、このユーザーがフォルダーを読めるか確認してください。

<details>
<summary>Docker Compose</summary>

`compose.yml` として保存し、`docker compose up -d` を実行します。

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

Synology NAS では [Container Manager の手順](https://github.com/TeiNam/AirComix-Server-Python/blob/main/deployment/synology/README.md)（韓国語）に従ってください。

> [!WARNING]
> 初期状態ではパスワードがなく、通信は暗号化されない HTTP です。家庭内ネットワークで使ってください。外から接続するときはパスワードを有効にし、VPN か HTTPS リバースプロキシの内側に置いてください。

## 動作の流れ

<img src="https://raw.githubusercontent.com/TeiNam/AirComix-Server-Python/main/docs/assets/workflow.ja.svg" alt="漫画をフォルダーに入れてサーバーを起動し、AirComix を接続する。サーバーはパスワードが有効なら確認し、一覧と表紙を送る。漫画を選ぶと圧縮ファイルからそのページだけを取り出してアプリに表示し、次のページでも同じ処理を繰り返す。パスワードが違うと接続の手順に戻る。" width="800">

フォルダーの表紙は中にある最初の圧縮ファイルから作ります。画像だけのフォルダーには表紙が付きません。

## 設定

環境変数で設定します。パスワードを有効にするには、イメージ名の前に次の 2 行を加えます。

```bash
  -e COMIX_ENABLE_AUTH=true \
  -e COMIX_AUTH_PASSWORD='your-password' \
```

| 変数 | 初期値 | 説明 |
|---|---|---|
| `COMIX_ENABLE_AUTH` | `false` | パスワードを求めます。5 回間違えると、そのアドレスを 60 秒間止めます |
| `COMIX_AUTH_PASSWORD` | なし | パスワード（6 文字以上）。ユーザー名は確認しません |
| `COMIX_SOURCE_ENCODING` | `EUC-KR` | 古い ZIP のファイル名に最初に試す文字コード。日本語の圧縮ファイルなら `shift_jis` |
| `COMIX_IMAGE_EXTENSIONS` | `["jpg", "jpeg", "gif", "png", "tif", "tiff", "bmp"]` | 表示する画像形式。WebP が必要なら `"webp"` を加えます |
| `COMIX_MAX_FILE_SIZE` | `104857600` | 送信できる最大ファイルサイズ（バイト）。上限は 1 GB |
| `COMIX_LOG_LEVEL` | `INFO` | ログの詳しさ |

リストは JSON 配列で書きます。カンマ区切りだけではサーバーが起動しません。

## ドキュメント

以下の文書は韓国語です。

| 文書 | 内容 |
|---|---|
| [設定](https://github.com/TeiNam/AirComix-Server-Python/blob/main/docs/CONFIGURATION.md) | すべての環境変数 |
| [Docker](https://github.com/TeiNam/AirComix-Server-Python/blob/main/docs/DOCKER.md) | イメージのタグ、GHCR、ソースからのビルド |
| [API](https://github.com/TeiNam/AirComix-Server-Python/blob/main/docs/API.md) | エンドポイントとレスポンス |
| [本番運用](https://github.com/TeiNam/AirComix-Server-Python/blob/main/docs/PRODUCTION.md) | Docker を使わず systemd と Nginx で運用 |
| [トラブルシューティング](https://github.com/TeiNam/AirComix-Server-Python/blob/main/docs/TROUBLESHOOTING.md) | よくある問題 |
| [開発](https://github.com/TeiNam/AirComix-Server-Python/blob/main/DEVELOPMENT.md) | ローカル環境、テスト、リリース |

## コントリビュート

不具合や提案は [Issues](https://github.com/TeiNam/AirComix-Server-Python/issues) へお寄せください。コードを変更する場合は[開発ガイド](https://github.com/TeiNam/AirComix-Server-Python/blob/main/DEVELOPMENT.md)を読み、プルリクエストを送ってください。

## ライセンス

[GPL-3.0-only](https://github.com/TeiNam/AirComix-Server-Python/blob/main/LICENSE). Copyright (C) 2025-2026 TeiNam

GPLv3 で公開されている PHP サーバー [song31/comix-server](https://github.com/song31/comix-server) を Python に移植し、機能を広げたプロジェクトです。

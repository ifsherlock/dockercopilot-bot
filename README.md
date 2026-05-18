# DockerCopilot Bot

Standalone Telegram Bot for DockerCopilot.

## Features

- Telegram commands for containers, images, status, updates, backups, and settings.
- Multi-instance DockerCopilot API support.
- HTTP/HTTPS and SOCKS5 proxy support.
- Safe short callback keys for image actions to avoid Telegram `BUTTON_DATA_INVALID`.

## Docker

```bash
docker run -d \
  --name dockercopilot-bot \
  -v ./config:/app/config \
  ghcr.io/ifsherlock/dockercopilot-bot:latest
```

The bot reads runtime config from `/app/config/config.json` by default. Override with `DOCKERCOPILOT_BOT_CONFIG`.

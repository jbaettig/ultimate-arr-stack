# Homepage dashboard

Single page with service tiles and live widgets, from `docker-compose.homepage.yml` (project `homepage`, image pinned).

| Item | Value |
|------|-------|
| URL | `http://NAS_IP:3000` (LAN only; not allowed through the Headscale ACL) |
| Config | `homepage/config/` on the NAS (gitignored, contains API keys) |
| Network | `arr-stack`, static IP `172.20.0.17` |
| Docker socket | not mounted |

## Deploy

```bash
mkdir -p homepage/config
# Create settings.yaml, widgets.yaml and services.yaml in homepage/config (see https://gethomepage.dev/configs/)
docker compose -f docker-compose.homepage.yml up -d
```

Widgets reach services by container IP: arr apps and downloaders through Gluetun (`172.20.0.3`), Jellyfin `172.20.0.4`, Seerr `172.20.0.8`, Pi-hole `172.20.0.5`.

## Widgets that need extra credentials

- **Jellyfin** (active streams): create an API key in Jellyfin → Dashboard → Advanced → API Keys, then add `widget: {type: jellyfin, url: http://172.20.0.4:8096, key: <key>, enableNowPlaying: true}`.
- **qBittorrent**: add `widget: {type: qbittorrent, url: http://172.20.0.3:8085, username: ..., password: ...}`.
- **Beszel**: needs a Beszel superuser login; `widget: {type: beszel, url: http://172.20.0.15:8090, username: <email>, password: ..., version: 2}`.

## Backup

Back up `homepage/config/`. It holds widget API keys, so keep it out of git and shares.

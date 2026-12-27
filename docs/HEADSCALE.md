# Headscale (self-hosted Tailscale control server)

Runs from `docker-compose.headscale.yml` (project `headscale`), independent of Gluetun and the arr stack.

## Requirements

| Item | Value |
|------|-------|
| DNS | `A` record `HEADSCALE_HOSTNAME` → your public IP, **DNS-only (not proxied)** |
| Router | Forward TCP 80 and 443 to `HEADSCALE_LAN_IP` (80 is needed for Let's Encrypt HTTP-01) |
| LAN IP | A free LAN IP (`HEADSCALE_LAN_IP`), reserved/outside the DHCP pool |
| `.env` | `HEADSCALE_LAN_IP=...` (also uses `TZ`); needs the Traefik macvlan network `ultimate-arr-stack_traefik-lan` |

Not possible behind CGNAT or if the ISP blocks inbound 80/443.

## Deploy

```bash
mkdir -p headscale/config headscale/data
# Official example for the pinned version, then edit server_url, listen_addr,
# TLS (tls_letsencrypt_*), dns.base_domain and unix_socket paths
curl -fsSL https://raw.githubusercontent.com/juanfont/headscale/v0.29.9/config-example.yaml -o headscale/config/config.yaml
docker compose -f docker-compose.headscale.yml up -d
```

Never use `down` on other stacks; `up -d` is enough here.

## Clients

```bash
docker exec headscale headscale users create <name>
docker exec headscale headscale preauthkeys create --user <id> --expiration 1h
tailscale up --login-server https://HEADSCALE_HOSTNAME --authkey <key>
```

## Subnet router and `.lan` DNS

`docker-compose.headscale-client.yml` runs a second Tailscale client (userspace mode, project `headscale-client`) that advertises `LAN_SUBNET`. It leaves any existing host-networked Tailscale container untouched.

```bash
docker exec headscale headscale preauthkeys create --user <id> --expiration 1h
TS_HEADSCALE_AUTHKEY=<key> docker compose -f docker-compose.headscale-client.yml up -d
docker exec headscale headscale nodes list-routes
docker exec headscale headscale nodes approve-routes --identifier <node-id> --routes <LAN_SUBNET>
```

In `config.yaml`, set `dns.nameservers.split` to `{ lan: [<Pi-hole IP>] }`.

## Notes

- Peers use Tailscale's public DERP relays by default (end-to-end encrypted). Embedded DERP is optional.
- The Docker host cannot reach its own macvlan IP; host-networked clients on the NAS reach Headscale via the public hostname (needs router hairpin NAT) or a Pi-hole record for it.

## Backup

Back up `headscale/config/` and `headscale/data/` (`db.sqlite`, `noise_private.key`). Losing them forces every client to re-enroll.

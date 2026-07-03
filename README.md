# docker-homelab

Docker Compose stacks for VM 102 — Proxmox homelab running on Ubuntu Server 24.04 behind a Cloudflare Tunnel with no port forwarding.

## Stacks

| Stack | Services | External URL |
|---|---|---|
| nextcloud | Nextcloud + MariaDB | https://cloud.munyakazi.org |
| nginx-proxy-manager | NPM | http://192.168.86.53:81 |
| cloudflared | Cloudflare Tunnel | — |
| wikijs | Wiki.js + PostgreSQL | https://wiki.munyakazi.org |

## Usage

1. Copy `.env.example` to `.env` and fill in your values
2. Deploy each stack via Portainer or `docker compose up -d`

## Security

- Never commit `.env` — already in `.gitignore`
- Database containers have no published ports
- External access via Cloudflare Tunnel only

## Related

- [Portfolio](https://munyakazi.org/proxmox-homelab/)
- [VM 100 WireGuard](https://github.com/JeanClaudeMunyakazi/wireguard-proxmox-homelab)
- [Documentation](https://wiki.munyakazi.org)

## License

MIT

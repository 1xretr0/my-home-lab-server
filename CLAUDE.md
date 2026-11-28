# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Docker Compose-based home media server for movie discovery, downloading (torrents), organization, and local network streaming.

## Architecture

The stack follows a pipeline: **Search → Download → Organize → Stream**

```
Radarr (movie mgmt) → Prowlarr (indexer search) → qBittorrent (download)
                                                         ↓
Jellyfin (streaming) ← media/movies/ ← Radarr (rename/move)
Bazarr (subtitles) ←──────────────────┘
```

Services reference each other by container name across two Docker bridge networks: `medianet` (backend: Seerr, Radarr, Sonarr, Prowlarr, qBittorrent, Bazarr) and `proxynet` (internet-facing: Caddy at fixed IP 10.77.0.10, Jellyfin, Seerr). Seerr is on both and is the only bridge; Jellyfin and Caddy have no route to the backend. DuckDNS uses the default project network (outbound only). Configuration is externalized to `.env` for portability across hosts.

**Network binding strategy**: Only Jellyfin and Seerr (request UI for family/friends) bind to `0.0.0.0` (LAN-accessible for TVs/phones). All admin UIs (Radarr, Sonarr, Prowlarr, qBittorrent, Bazarr) bind to `127.0.0.1` — accessible only from the host. qBittorrent also exposes its peer/listening port (51413 TCP+UDP) on all interfaces for torrent connectivity. Caddy (HTTPS reverse proxy, DuckDNS DNS-01 certs) binds 443 on all interfaces and is the only entry point for internet access (router forwards 443 only); it routes `jellyfin.` and `seerr.` subdomains to those containers.

**Seerr config exception**: Seerr uses the `seerr-data` named volume instead of `${CONFIG_PATH}/seerr`, because on Windows bind mounts (SMB) lack file locking and corrupt its SQLite DB.

**Resource limits**: Jellyfin is capped at 3 CPUs / 4GB RAM via deploy limits (tuned for the Ryzen 5 5600 + 32GB host). Other services have no explicit limits.

**Volume mount design**: Radarr mounts the entire `/data` root (movies + downloads) so it can hardlink/move files from downloads into the library without copying. Other services mount only what they need.

## Commands

```bash
# Start all services
docker compose up -d

# Stop all services
docker compose down

# View logs (follow)
docker compose logs -f <service-name>

# Update images and recreate containers
docker compose pull && docker compose up -d

# Check container status
docker compose ps
```

## Configuration

All paths and ports are defined in `.env`. Inter-service communication uses container names as hostnames (e.g., `http://radarr:7878` from Prowlarr).

## Key Constraints

- `.env` must never be committed with real credentials; `.gitignore` covers `credentials.json`, `.env`, `/config`, and `/media`
- When adding new services, place them on `medianet` (backend) — only add to `proxynet` if it must be reachable via Caddy — and follow the existing pattern (PUID/PGID/TZ env vars, config volume at `${CONFIG_PATH}/<service>:/config`)
- Admin UIs bind to `127.0.0.1` — only Jellyfin (streaming), Seerr (requests) and torrent peer ports should be LAN-exposed
- Radarr needs access to both `movies/` and `downloads/` under a single `/data` mount to enable atomic moves

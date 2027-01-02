# CLAUDE.md

Guidance for working in this repository.

## What this is

A personal [Umbrel Community App Store](https://github.com/getumbrel/umbrel-apps).
Umbrel users add it by URL and install the apps it publishes.

- Store id: `mathieu` — display name: `Mathieu's Umbrel` (shown in umbrelOS as "Mathieu's Umbrel App Store")
- Defined in `umbrel-app-store.yml`
- This is a personal side project. It is **not** related to Primo (the owner's
  employer). Don't name things after Primo.

## Style

- **Keep files clean — don't add explanatory comments everywhere.** No running
  commentary in `docker-compose.yml`, `renovate.json`, workflows, or `umbrel-app.yml`.
  Only a comment that is load-bearing (e.g. a `# renovate:` annotation) or warns
  of a genuine footgun. Put the "why" in the commit message, not the file.

## Repository layout

```
umbrel-app-store.yml        # store id + name
<app-id>/
  umbrel-app.yml            # store listing metadata
  docker-compose.yml        # the app's services
packages/                   # this store's own code (Bun workspaces): core, widgets
```

Every app id **must** be prefixed with the store id `mathieu-`.
Example: `mathieu-healarr`. The folder name equals the app id.

Current apps:
- `mathieu-healarr` — Healarr (media library health monitoring, web UI on 3090; *arr apps and scan paths are added by the user in its setup wizard; media read-only at /downloads so the *arr root folders work as scan paths)
- `mathieu-boxarr` — Boxarr (box office tracking, syncs with Radarr; web UI on 8888, host port 8891 — 8888 is the official `influxdb`)
- `mathieu-tracearr` — Tracearr (Plex/Jellyfin/Emby monitoring, web UI on 3000, host port 3009 — 3000 is the official `thunderhub`; single-container "supervised" image with bundled TimescaleDB + Redis; `mem_limit: 3g` as upstream's example: without a limit its entrypoint tunes PostgreSQL for the host's whole RAM; no `ulimits:` since the entrypoint raises nofile itself and a value above dockerd's hard limit stops the container from starting)
- `mathieu-cleanuparr` — Cleanuparr (download queue cleanup for the *arr stack, web UI on 11011)
- `mathieu-profilarr` — Profilarr (quality profiles/custom formats manager for Radarr/Sonarr, web UI on 6868; 2 services: server + optional parser)
- `mathieu-maintainerr` — Maintainerr (rule-based Plex library cleanup, web UI on 6246; the image runs as 1000, so `data/opt-data/.gitkeep` is shipped to pre-own /opt/data)
- `mathieu-reclaimerr` — Reclaimerr (rule-based cleanup for Jellyfin/Plex/Emby: candidates, protection/deletion requests, deletes or moves through Radarr/Sonarr on a schedule the user enables; web UI on 8000, host port 8011 — 8000 is the official `zeronote`; runs as root, drops to PUID/PGID 1000 via gosu, `/app/data` holds the SQLite db, logs and the generated `secrets.env` (JWT + encryption key); first visit shows its setup wizard (admin password, username `admin`), Umbrel login kept; /downloads read-write (it deletes or moves files); `host.docker.internal:host-gateway` so the host-network Plex is `http://host.docker.internal:32400`)
- `mathieu-shredarr` — Shredarr (Jellyfin/Plex delete → Sonarr/Radarr/Seerr/torrent client cleanup after seeding rules, web UI on 8089, host port 8188 — 8089 is the official `vaultwarden`; image `ghcr.io/jimbos-slop-shop/shredarr` since 2.3.2, the project moved there from `jschaef80/shredarr`, whose image stopped at 2.3.0; `user: 1000:1000` (image has no USER) with `data/config/.gitkeep`, config at /config, /downloads read-write (it unpacks RARs there for Undo); own password; Jellyfin (bridge) posts its webhook straight to `http://mathieu-shredarr_server_1:8089`, Plex is watched through the library folders and reached at `http://host.docker.internal:32400` via host-gateway)
- `mathieu-agregarr` — Agregarr (Plex collections + Home/Recommended hubs from Trakt/IMDb/TMDb/Letterboxd/Tautulli/Overseerr, web UI on 7171; the maintained `bitr8/agregarr` fork, upstream `agregarr/agregarr` stalled in April 2026; Overseerr-based, Plex OAuth setup wizard, PUID/PGID 1000 + UMASK 022 (upstream: without them it runs as root and its folders break *arr imports), config at /app/config; `host.docker.internal:host-gateway` so the host-network Plex can be added by hand; /downloads mounted for its "Coming Soon" placeholder folders)
- `mathieu-silo` — Silo (Go + PostgreSQL media server, pre-release; omnibus image `ghcr.io/silo-server/silo-server` with bundled PostgreSQL 18 (pgvector) + Redis under s6, Meilisearch off; tags are `build-N` (no releases yet): Renovate uses a `build-` versioning regex and runs on Mondays only, since upstream publishes several builds a day, and `version` is the tag; web UI on 8080, host port 8193 (8090 is the official `urbit`, 8096 the official `jellyfin`); Jellyfin-compatible listener on 8096 published as host port 8196 for Jellyfin clients, other apps use `http://mathieu-silo_server_1:8096`; the Audiobookshelf listener (13378) is not published (13378 is the official `audiobookshelf`); `SECRET_KEY: ${APP_SEED}` (64 chars, encrypts stored secrets, never change it); PUID/PGID 1000 (the image defaults to 911), `/init` needs root so no `user:`; `POSTGRES_TUNE_MEMORY: 512MB` caps the auto-tuning that otherwise sizes PostgreSQL from the host RAM; `GPU` permission: the image's init adds its user to the groups owning `/dev/dri` and NVIDIA devices, so VA-API/NVENC only need choosing in its playback settings; media at /downloads read-only (Silo never manages files); `PROXY_AUTH_ADD: false`: own accounts, and its apps sign in directly; upstream's `cap_add: [NET_ADMIN]` (BBR, TCP send buffer) is left out and the direct-connection UDP port 8094 not published (8094 is the official `qbittorrent`))
- `mathieu-posterizarr` — Posterizarr (poster/title card maker for Plex, FastAPI web UI on 8000, host port 8007; `user: 1000:1000` with `data/{config,assets,assetsbackup,manualassets}/.gitkeep`; Plex at `http://host.docker.internal:32400` via host-gateway, set in its onboarding with Plex OAuth "Auto-Fetch Token"; Sonarr/Radarr webhook `http://mathieu-posterizarr_server_1:8000/api/webhook/arr?api_key=…`)
- `mathieu-labelarr` — Labelarr (TMDb keywords → Plex labels; headless Go daemon, nginx `web` status sidecar on host port 9095; all wiring is `environment:` settings the user fills in: `TMDB_READ_ACCESS_TOKEN`, `PLEX_TOKEN`, `USE_RADARR`/`RADARR_URL`/`RADARR_API_KEY`, same for Sonarr; compose keeps the defaults (`USE_*` false, Umbrel URLs) since umbreld only injects saved settings; Plex reached at `host.docker.internal:32400`; upstream exits on any missing setting or failed connection, so `server` loops `until ./labelarr | tee /data/labelarr.log … sleep 60` and the status page reads that log; `WEBHOOK_ENABLED` on 9090 behind the sidecar, app_proxy whitelists `/webhook` for Plex (host network) at `http://127.0.0.1:9095/webhook`)
- `mathieu-lingarr` — Lingarr (subtitle translation for Radarr/Sonarr, web UI on 9876, host port 9877 — 9876 is the official `sabnzbd`; embedded SQLite, media at /downloads; `user: 1000:1000` (the image has no USER and no PUID support), `hooks/pre-start` hands a root-era /app/config to 1000; Radarr/Sonarr set by the user in Settings → Integrations)
- `mathieu-bazarr-plus` — Bazarr+ (LavX's hard fork of Bazarr: Discover and standalone folder/Jellyfin/Emby sources without Sonarr/Radarr, provider and translator plugins, in-process AI translation, OCR; web UI on 6767, host port 6768 — 6767 is the official `bazarr`, a separate app with its own data; starts as root, chowns /config and drops to PUID/PGID 1000 via setpriv, config at /config, /downloads read-write (subtitles are written next to the videos); upstream's `read_only`/`cap_drop`/`no-new-privileges` hardening is left out; bundled `flaresolverr` sidecar (`shm_size: 1gb`, `mem_limit: 2g`) preset with `FLARESOLVERR_URL` for the Cloudflare-protected providers, instead of upstream's managed containers, which need the Docker socket; no login by default, Umbrel login kept, app_proxy whitelists `/api/*` like the official Bazarr (webhooks, Distribution Hub clients, all behind Bazarr+'s API keys); while no login is configured Bazarr+ answers only IPs, single-label names and local suffixes such as `.local` (421 "does not recognize this address" otherwise), so `BAZARR_ALLOWED_HOSTS` is an `environment:` setting for a tunnel domain; Sonarr/Radarr forms take host and port apart (`radarr_server_1`, 7878); installing or enabling providers restarts its backend (about a minute) behind the supervisor that keeps port 6767; image tags have no `v`, and the registry also holds `rc`/`beta`, `sha-*` and bare commit tags, so Renovate uses a strict `X.Y.Z` versioning regex)
- `mathieu-sublarr` — Sublarr (all-in-one subtitle manager + LLM translator, web UI on 5765; runs as root, drops via gosu; media at /downloads)
- `mathieu-byparr` — Byparr (Cloudflare-bypass proxy, drop-in FlareSolverr replacement for Prowlarr/Jackett, API on 8191, host port 8192 — 8191 is the official `flaresolverr`; no config, Prowlarr points at `http://mathieu-byparr_server_1:8191`; runs a headless browser so `shm_size: 2gb`, and `/tmp` on tmpfs against disk wear (not upstream's `/cache` one: the image ships its stealth Firefox there, a tmpfs hides it and Byparr re-downloads it on every start); the tile shows the FastAPI docs page)
- `mathieu-suggestarr` — SuggestArr (recommendations from Plex/Jellyfin/Emby watch history, requested through Jellyseerr/Overseerr, web UI on 5000, host port 5009 — 5000 is the official `satsale`; TMDb or OpenAI-compatible LLM, setup wizard in-UI; config at /app/config/config_files)
- `mathieu-cross-seed` — cross-seed (automatic cross-seeding across trackers; v7 pre-release `7.0.0-N` with its own web UI on 2468, app_proxy points at the daemon, Umbrel login kept; first visit creates the cross-seed account, only within 5 minutes of the start (upstream's signup window, restart to reopen it); `user: 1000:1000` like Transmission (upstream requires the torrent client's uid, no PUID support), `hooks/pre-start` hands files left by the root era to 1000; v7 keeps its settings in `cross-seed.db` and imports a `config.js` once, renaming it `config.js.bak`: the entrypoint seeds a `config.js` (Transmission client, empty torznab list) only when neither `config.js` nor `cross-seed.db` exists, i.e. on a fresh install; one-way upgrade, v6 can't read the v7 database; Renovate uses a versioning regex with a numeric `prerelease` group: docker versioning reads `-26` as a compatibility suffix and would never leave `7.0.0-26`; old installs may still spread a frozen `umbrel-autoconfig.json` from the removed auto-wiring)
- `mathieu-transmission-vpn` — Transmission VPN (linuxserver Transmission with `network_mode: service:gluetun`, web UI on 9091 at `/transmission/web/`, host port 9097 — 9091 is the official `transmission`; Gluetun, any provider: `VPN_SERVICE_PROVIDER`, `VPN_TYPE` (wireguard default), WireGuard/OpenVPN credentials, `SERVER_COUNTRIES`, `VPN_PORT_FORWARDING`, `PORT_FORWARD_ONLY` are `environment:` settings, no provider in compose; without provider + credentials Gluetun's wrapper waits instead of exiting (an exit loop breaks the install); Gluetun pinned to v3.40.x and Renovate skips v3.41.x: on a real Umbrel, 3.41.3 with ProtonVPN WireGuard fails its startup check in a loop (DNS i/o timeout, then TLS EOF) while 3.40.0 connects at once (gluetun #3069); `NET_ADMIN` only (no `/dev/net/tun` mapping: Docker's default device rules let Gluetun create it); `server` waits for `data/gluetun/ip` (Gluetun's public IP file, removed at each start) before `/init`, so Transmission never runs outside the tunnel; `port-sync` (same Transmission image, sh loop in Gluetun's network) sets `data/gluetun/forwarded_port` as peer port with `transmission-remote` when Transmission's listen port differs, and with `VPN_PORT_FORWARDING` on (that setting is injected into it too) runs `-pt` every 5 minutes: two closed checks in a row (or no forwarded port) restart the VPN through Gluetun's control server (`PUT /v1/vpn/status` stopped/running, the only route of the API key `${APP_SEED}` in the wrapper's `/tmp/auth.toml`), at most every 15 minutes, hourly after 3 attempts, because ProtonVPN sometimes refuses the NAT-PMP renewal while the tunnel stays up and Gluetun never gets a port back; other apps reach it at `mathieu-transmission-vpn_gluetun_1:9091`; `implements: [transmission]` (umbrelOS 2.0 dependency alternatives) so Radarr/Sonarr/Prowlarr/Lidarr/Readarr/cross-seed can pick it in Settings → Connections instead of the official Transmission, which can then be uninstalled; their `media-app-configurator` only adds a Transmission client when none exists, but its host is hard-coded `transmission_server_1`, so on a fresh *arr install the user points that client at the VPN one by hand; the flow reads a real ProtonVPN key from `PROTON_WG_KEY` (cloud secret) or `~/.umbrel-verify/proton-wg-key`, `ignoreHealth` since Gluetun is unhealthy until settings are saved)
- `mathieu-qbittorrent-vpn` — qBittorrent VPN (hotio qBittorrent, the image of the official `qbittorrent` app, with `network_mode: service:gluetun`, web UI on 8080, host port 8185 — 8094 is the official `qbittorrent`, 8098 `calibre-web`; same Gluetun service, settings, waiting wrapper, `/tmp/auth.toml` and VPN-restart watchdog as Transmission VPN; `server` waits for `data/gluetun/ip` or Gluetun's healthcheck (127.0.0.1:9999, not listening while Gluetun waits for its settings, so never outside the tunnel) before `/init`: Gluetun fetches the public IP only once per tunnel start and doesn't retry, so a DNS timeout at that moment leaves the file missing; a seeded `data/config/config/qBittorrent.conf` (laid down at install only; hotio's profile is `/app` with `/app/qBittorrent` → `/config`) sets `/downloads` as save path, UPnP off, CSRF and Host header checks off and `WebUI\LocalHostAuth=false`, so `port-sync` (same image, sh loop in Gluetun's network) talks to the API at 127.0.0.1:8080 without a login: once (marker `data/config/.webui-password-set`) it sets the login to `admin` / `${APP_PASSWORD}` (`deterministicPassword`), once (marker `data/config/.webui-csrf-off`) it turns off the CSRF and Host header checks (with them on, opening the UI through app_proxy answers `Unauthorized`; the Umbrel login stays in front), then sets the forwarded port as `listen_port` when it differs; qBittorrent has no port test, so the watchdog asks `portcheck.transmissionbt.com/<port>` (what Transmission's `-pt` calls) from inside the tunnel; tags are `release-X.Y.Z`: Renovate uses a `release-` versioning regex + `extractVersion`, and `validate_apps.py` strips `release-`; `implements: [transmission]` only so it satisfies the `transmission` dependency of Radarr/Sonarr/Prowlarr/Lidarr/Readarr/cross-seed and Transmission can be uninstalled: it doesn't speak Transmission's RPC, but their `media-app-configurator` targets `transmission_server_1` whatever the provider, so nothing calls it as Transmission; the *arr use it as a qBittorrent download client added by hand; other apps reach it at `mathieu-qbittorrent-vpn_gluetun_1:8080`)
- `mathieu-gluetun` — Gluetun (the VPN alone, shared through its HTTP proxy for the apps the user points at it: Prowlarr Indexer Proxies with a tag, or any app's proxy setting; nginx `web` status sidecar on host port 8885 (8888/8889 are official apps) shows the VPN's public IP and the setup; proxy at `mathieu-gluetun_gluetun_1:8888`, not published, `HTTPPROXY_USER: proxy` + `HTTPPROXY_PASSWORD: ${APP_PASSWORD}` (`defaultUsername: proxy` + `deterministicPassword`), `HTTPPROXY_STEALTH` on; same VPN settings and waiting wrapper as Transmission VPN, no port forwarding (useless through a proxy); the control server is private by default in Gluetun, the wrapper writes `/tmp/auth.toml` giving only `GET /v1/vpn/status` and `GET /v1/publicip/ip` to the API key `${APP_SEED}`, which the sidecar sends; 3.40 has no `HTTP_CONTROL_SERVER_AUTH_DEFAULT_ROLE`; torrent clients stay on Transmission VPN, the listing says why; one more VPN device with the provider)
- `mathieu-d3x` — D3X (V3X tracker's companion: cross-seed onto V3X, publish, media library match, H&R tracking; Go web UI on 8733; image runs as 1000, config at /config with `data/config/.gitkeep`, /downloads read-write for its optional links folder; `D3X_TOKEN: ${APP_SEED}` replaces the `/auth?t=` link from the logs: an nginx `web` sidecar (the app_proxy target, Umbrel login kept) sends `Cookie: d3x_session=${APP_SEED}` on every request; `stop_grace_period: 1m` lets a running batch finish its upload; Transmission (VPN) added by the user in its Settings)
- `mathieu-sortarr` — Sortarr (reads the user's ratio/buffer/freeleech from private trackers' APIs and sets Prowlarr indexer priorities from it, plus a ratio-protection tag in Prowlarr/Radarr/Sonarr; SvelteKit adapter-node on 3000, host port 9697 — 9696 is the official `prowlarr`; image runs as `node` (1000), JSON files at /app/data, `data/sortarr/.gitkeep`; no `ORIGIN` (one fixed origin breaks either the LAN or a tunnel; login is a JSON `fetch`, which SvelteKit's CSRF check doesn't cover): Sortarr marks its session cookie `Secure` when the request URL is https, and adapter-node assumes https without `ORIGIN` or `PROTOCOL_HEADER` (browsers then drop the cookie over plain HTTP, login loop), so `PROTOCOL_HEADER`/`HOST_HEADER` are set and an nginx `web` sidecar (the app_proxy target) sends one clean `X-Forwarded-Proto` like Seek (app_proxy appends its own, and adapter-node answers 400 to a comma list); the flow browses by the host's IP; own login (first visit creates the admin, captcha on by default) behind the Umbrel login kept, since nothing outside the browser calls it; `dependencies: [prowlarr]`; anonymous telemetry on by default (off in its Configuration); its in-app updater rebuilds inside the container, so the listing says to update from umbrelOS; UI in French; gallery from upstream's imgur screenshots, copied into the repo)
- `mathieu-trailarr` — Trailarr (auto-downloads trailers for Radarr/Sonarr library, web UI on 7889; login admin/trailarr; config at /config, media at /downloads)
- `mathieu-slskd` — slskd (Soulseek client, web UI on 5030; runs as `user: 1000:1000` so `data/app/.gitkeep` is shipped to pre-own `/app`; SLSKD_REMOTE_CONFIGURATION lets users set Soulseek creds and API keys in-UI; default web login slskd/slskd; downloads to /downloads/soulseek/complete; publishes P2P port 50300)
- `mathieu-soularr` — Soularr (bridges Lidarr wanted list → slskd → Lidarr import, web UI on 8265 with a config editor; ships a seeded `data/config/config.ini` with the Umbrel hosts (lidarr_server_1, mathieu-slskd_server_1) and upstream's placeholder API keys the user replaces; needs slskd + Lidarr)
- `mathieu-sportarr` — Sportarr (sports PVR à la Sonarr/Radarr, host port 1867/web UI 1867; Docker Hub image pinned by multi-arch index digest, linuxserver-style PUID/PGID, config at /config, media at /downloads)
- `mathieu-tdarr` — Tdarr (automated transcoding + library health checks, host port 8267/web UI 8265, Server port 8266; internalNode=true so it transcodes standalone; config split across /app/server + /app/configs + /app/logs, transcode cache at /temp, media at /downloads; GPU through the `GPU` permission)
- `mathieu-kapowarr` — Kapowarr (comic book library manager à la *arr, web UI on 5656; Docker Hub tag has `v` prefix; PUID/PGID 1000, db at /app/db, root folder /downloads/comics)
- `mathieu-uchiyomi` — Uchiyomi (manga/manhwa/webtoon server + reader + chapter downloader, web UI on 3000, host port 8110; packaged after upstream's own `deploy/umbrel/uchiyomi` (its official-store PR getumbrel/umbrel-apps#6055 was open on 2026-11-24): single image with embedded PostgreSQL 16 in /data (no DATABASE_URL), entrypoint starts as root, chowns its paths and drops to PUID/PGID 1000; `JWT_SECRET: ${APP_SEED}` instead of upstream's `exports.sh`; first visit creates the admin (no default password), `/api/setup*` stays behind the Umbrel login; library read from `Downloads/manga` at /library (a `folderAccess` slot), its own downloads in `data/downloads` (/library-dl); bundled `flaresolverr` sidecar (`shm_size: 1gb`, `mem_limit: 2g`) at `mathieu-uchiyomi_flaresolverr_1:8191`; no Mihon extension engine (Suwayomi), `UCHIYOMI_PLATFORM: umbrel` tells Admin → Sources so; app_proxy whitelists `/opds*`, `/img*`, `/api*`, `/healthz`, `/auth/me` for OPDS readers and the Mihon extension, each protected by Uchiyomi's own tokens; `PUBLIC_ORIGIN` (CORS, OPDS links) from `${DEVICE_DOMAIN_NAME}`, cookies are `secure: auto` so the IP works too; image tags carry a `v`, Renovate uses `extractVersion`)
- `mathieu-shoko` — Shoko Server (anime collection manager: hashes files, identifies them on AniDB, feeds Jellyfin/Plex/Kodi through Shokofin, Shoko Relay, Shokodi; web UI on 8111 at `/webui`, host port 8113 — 8111 is the official `readur`, 8112 `papra`; root-started, creates its user from PUID/PGID 1000 and drops via gosu, everything under `/home/shoko/.shoko` (`data/shoko`); `shm_size: 256m` as upstream's docs; /downloads read-write (it renames and moves files), the same path as Jellyfin so Shokofin's paths line up; `PROXY_AUTH_ADD: false`: own accounts (first-run wizard creates the admin, then asks for an AniDB account), and Shokofin (`http://mathieu-shoko_server_1:8111`), Shoko Relay from the host-network Plex (`http://127.0.0.1:8113`) and desktop clients sign in themselves; AniDB's UDP client port 4556 is outbound only, not published; image tags carry a `v` and come with `-amd64`/`-arm64` and `daily` variants, Renovate uses `extractVersion`)
- `mathieu-chaptarr` — Chaptarr (ebook/audiobook manager, Readarr re-work, web UI on 8789 — not Readarr's 8787, host port 8790 — 8789 is the official `downtify`; no public GitHub repo yet, Docker Hub only; PUID/PGID 1000, config at /config, root folder /downloads/books)
- `mathieu-scryer` — Scryer (whole *arr stack in one Rust binary: movies/series/anime, web UI on 8080, host port 8380; runs as root + PUID/PGID, config at /config, libraries under /downloads for hardlinks)
- `mathieu-weaver` — Weaver (Usenet downloader by the Scryer authors; download+PAR2 repair+extraction in one pipeline, web UI on 9090, host port 9390; bootstrap login `admin` / `${APP_PASSWORD}` + `deterministicPassword` (shown as default credentials, unique per Umbrel) via WEAVER_BOOTSTRAP_LOGIN_* env, only read on first start; Umbrel login kept, app_proxy whitelists only what the browser extension calls without cookies: OAuth metadata, `/oauth/register`, `/oauth/token`, `/oauth/revoke`, and `/graphql`, which always wants a Weaver credential; the consent page `/oauth/authorize` stays behind the Umbrel login; the extension needs the plain-HTTP address: behind an HTTPS tunnel Weaver announces an `http://` issuer and the extension refuses the mismatch)
- `mathieu-pulsarr` — Pulsarr (Plex watchlist → Sonarr/Radarr in real time, web UI on 3003, host port 3023 — 3003 is the official `btcpay-server`; PUID/PGID 1000, data at /app/data; `baseUrl`/`port` env pre-set to `http://mathieu-pulsarr_server_1:3003` so *arr webhooks reach it — env overrides the UI value; Sonarr/Radarr added by the user in its UI)
- `mathieu-dispatcharr` — Dispatcharr (IPTV M3U/EPG manager + HDHomeRun emulation, web UI on 9191; AIO image with bundled Postgres + Redis, data at /data; `PROXY_AUTH_ADD: false` because Plex (host network) and IPTV clients hit `/hdhr`, `/output/*`, `/proxy/*` and root-level Xtream paths through app_proxy, and Dispatcharr has its own login; the host-network Plex app can't reach the Umbrel's own LAN IP on app ports, so it must use `http://127.0.0.1:9191/hdhr`)
- `mathieu-arr-mcp` — arr-mcp (MCP server for the whole *arr/Plex/Jellyfin stack, web UI + `/mcp` on 6060, host port 6061 — 6060 is the official `booklore`; claim-on-first-visit login, services added in-UI by the user; app_proxy `PROXY_AUTH_WHITELIST` opens `/mcp*` + `/.well-known/*` so MCP clients bypass Umbrel login with the bearer token)
- `mathieu-freshrss-mcp` — FreshRSS MCP (MCP server for the official `freshrss` app, `/mcp` on host port 6262 → container 8080; the user enables the API in FreshRSS and enters `FRESHRSS_USERNAME`/`FRESHRSS_API_PASSWORD` as `environment:` settings (injected into `server` and `widget`); `deterministicPassword` → `${APP_PASSWORD}` is the bearer `API_KEY`, shown as default credentials; `FRESHRSS_BASE_URL` (article links) built from `${DEVICE_DOMAIN_NAME}`; image is `latest@digest` (upstream has no version tags), so bump `version` with `-patch.N` to ship digest updates; amd64 only; `widget` service (umbrel-widgets image) serves the `unread`/`overview` widgets, and the `web` sidecar's `/freshrss` redirects to FreshRSS on port 3432 so clicking the widget opens it)
- `mathieu-muxarr` — Muxarr (strips unwanted audio/subtitle tracks by remuxing, no re-encode; web UI on 8183, host port 8186 — 8183 is the official `lunalytics`, 8184 `fedimintd`; PUID/PGID 1000, config at /config, media at /downloads; Blazor setup wizard sets the webhook URL to `http://mathieu-muxarr_server_1:8183`)
- `mathieu-neutarr` — NeutArr (maintained, hardened Huntarr fork: periodically triggers searches for missing/cutoff-unmet media in Sonarr/Radarr/Lidarr/Readarr/Whisparr, web UI on 9705; PUID/PGID 1000, config at /config; `NEUTARR_SETUP_TOKEN: ${APP_PASSWORD}` + `deterministicPassword` so the first-run setup token is the default password shown by umbrelOS instead of a token buried in the logs)
- `mathieu-tunarr` — Tunarr (live TV channels built from Plex/Jellyfin/Emby or local folders, web UI on 8000, host port 8023 — 8020 is the official `super-productivity`; runs as root, config at /config/tunarr, media at /downloads read-only; app_proxy `PROXY_AUTH_WHITELIST` opens only the HDHomeRun/M3U/XMLTV/stream paths so Plex (host network, must use `http://127.0.0.1:8023`) and IPTV clients reach it while the UI stays behind Umbrel login; amd64 only — arm64 is a separate `-arm64` tag)
- `mathieu-mcp-memory` — MCP Memory (doobidoo/mcp-memory-service `-slim` image: persistent semantic memory for AI agents, dashboard + `/mcp` on 8000, host port 6363; runs as `user: 1000:1000` with `HOME=/data` so the ~80 MB ONNX embedding model downloaded on first start lands in `data/memory/.cache`; SQLite at `data/memory/db`, daily backups; `MCP_API_KEY: ${APP_PASSWORD}` + `deterministicPassword`, the dashboard asks for that key too; nginx `web` sidecar maps `?token=` → `Authorization: Bearer` for Home Assistant; app_proxy `PROXY_AUTH_WHITELIST` opens `/mcp*` + `/api/health`; mDNS off)
- `mathieu-metamcp` — MetaMCP (MCP gateway/aggregator: STDIO + remote MCP servers → namespaces → endpoints, web UI on 12008; own Postgres 18 sidecar `db` like Ryot; frontend (12008) proxies the backend (12009) in the same container; `APP_URL` from `${DEVICE_DOMAIN_NAME}` (Better Auth base URL); no `NEXT_PUBLIC_APP_URL`, so the browser falls back to its own origin for the endpoint URLs it shows and skips the "Domain Mismatch" banner when opened by IP or Tailscale, `EXTRA_TRUSTED_ORIGINS: "*"`, and an nginx `web` sidecar (the app_proxy target) with `proxy_cookie_domain ~.+ $host`: upstream hard-codes Better Auth `crossSubDomainCookies`, so the session cookie carries `Domain=<APP_URL host>` and browsers drop it from the IP or Tailscale (login loop); `BETTER_AUTH_SECRET: ${APP_SEED}`; the user signs up in the UI, then turns on "Disable UI Registration" (the `BOOTSTRAP_*` env of upstream's example.env is only on `main`, not in 2.4.22); the image runs as nextjs (1001), so `/home/nextjs` (npx/uvx caches of STDIO servers) is `data/home`, handed to 1001 by `hooks/pre-start`; `npm_config_manage_package_manager_versions: "false"`: otherwise the entrypoint's `pnpm exec drizzle-kit migrate` downloads pnpm 9.0.0 (the repo's `packageManager`) on every start and hangs without internet; `TRANSFORM_LOCALHOST_TO_DOCKER_INTERNAL` + host-gateway so `localhost:<port>` servers hit the Umbrel host; app_proxy `PROXY_AUTH_WHITELIST` opens `/metamcp/*` (endpoints, API key auth), `/.well-known/*`, `/oauth/*`, `/register`, `/health`)
- `mathieu-agentgateway` — agentgateway (Linux Foundation MCP gateway, Rust; multiplexes remote MCP targets behind one endpoint and passes the client's `initialize` capabilities through, so MCP Apps work behind it, unlike MetaMCP; MCP listener on 3000, admin UI on 15000 (`ADMIN_ADDR: 0.0.0.0:15000`, localhost-only by default), host port 15080; an nginx `web` sidecar (the app_proxy target) sends `/mcp` and `/sse` to 3000 and the rest to the UI, app_proxy whitelists `/mcp,/mcp/*,/sse,/sse/*`; config is a file, `data/config/config.yaml`, seeded at install with one route, an `apiKey` policy read from the `api_key` query parameter with `key: $API_KEY` (agentgateway shell-expands the file; `API_KEY: ${APP_PASSWORD}` + `deterministicPassword`; the UI saves edits into the file and keeps `$API_KEY` as written) and an MCP backend with `failureMode: failOpen` and no targets (the user adds them in the UI, bearer tokens as each target's `backendAuth`); `IPV6_ENABLED: "false"`: the readiness server binds `[::]` and exits on hosts without IPv6 in Docker; `SESSION_KEY: ${APP_SEED}` (64 hex chars, AES): without it agentgateway generates a key and writes it into the config file; runs as `user: 1000:1000`; host-gateway for umbrelOS's `http://host.docker.internal/mcp`; no npx/uvx in the image, remote targets only; image tags carry a `v`)
- `mathieu-adguard-mcp` — AdGuard MCP (Samik081/mcp-adguard-home, 65 tools, MCP on container 3000 at `/`, host port 6464; reaches the official host-network `adguard-home` at `http://host.docker.internal:8095` via `host-gateway`; AdGuard passwords are bcrypt-hashed so the user enters their AdGuard admin login in the app settings (`environment:` ADGUARD_USERNAME/PASSWORD/ACCESS_TIER); upstream exits when it can't connect, so `server` wraps it in an `until … sleep 30` loop instead of crash-looping; upstream HTTP has no auth, so the nginx `web` sidecar checks the token (`${APP_PASSWORD}`, `?token=` or bearer) itself, serves a status page and returns 503 JSON while not connected)
- `mathieu-umbrel-mcp-bridge` — Umbrel MCP Bridge (nginx only, no data; host port 6161, `PROXY_AUTH_ADD: false`; `/mcp?token=umbrelmcp_…` → `Authorization: Bearer` → umbreld `/mcp` via `host.docker.internal:host-gateway`, which lan-ingress routes to umbreld for any Host; for Home Assistant's header-less MCP client)
- `mathieu-notifiarr` — Notifiarr (client for notifiarr.com: Discord notifications, dashboard, TRaSH sync and service checks for the *arr stack/Plex, web UI on 5454; runs as `user: 1000:1000`, config written by upstream at `/config/notifiarr.conf`, `hostname: ${DEVICE_HOSTNAME}` since notifiarr.com lists clients by hostname; no `DN_UI_PASSWORD` on purpose: upstream shows only its API key page (no login) until a notifiarr.com key is set, then logs in with notifiarr.com credentials until a local password is set in its profile page, and an env password would override that one at every start; apps added by the user in its UI, no `DN_*` env (they override the config file); `host.docker.internal:host-gateway` so Plex can be added at `http://host.docker.internal:32400`; app_proxy whitelists `/plex` for Plex's webhook at `http://127.0.0.1:5454/plex?token=<API key>`)
- `mathieu-spotarr` — Spotarr (the owner's own app: shared Instagram reel → movie/show identified by an LLM + TMDB → requested through Seerr; web UI + Connect API on 3000, host port 3838; `PROXY_AUTH_ADD: false` because the iOS Shortcut and Home Assistant call `/api` with Spotarr's own token, and the UI has its own sign-in; `API_TOKEN: ${APP_PASSWORD}` + `deterministicPassword` so the default password shown by umbrelOS is the API token; runs as `user: 1000:1000`, SQLite at `/data`; Seerr set by hand in its Settings, `http://jellyseerr_server_1:5055`; since 0.8.0 a read-only MCP server at `/mcp?token=<MCP token>` (the token is in Settings → Access, separate from the API token), reachable through app_proxy thanks to `PROXY_AUTH_ADD: false`)
- `mathieu-unpackerr` — Unpackerr (extracts .rar/.7z/.zip downloads so Radarr/Sonarr/Lidarr can import them; headless, nginx `web` status sidecar on host port 5657 reads Unpackerr's `/metrics` (container 5656, not published) and tails `data/config/unpackerr.log` (`UN_LOG_FILE_MODE: 0644` so nginx can read it); runs as `user: 1000:1000`, all config via `UN_*` env; `UN_<APP>_0_URL`/`_API_KEY` are `environment:` settings, compose keeps the Umbrel URLs as defaults; an empty key makes Unpackerr skip that app; since v1.0 `/metrics` needs an API key with `system:metrics:read` (nothing makes it public again), so compose defines a `metrics` role and an API key `${APP_SEED}` with `UN_WEBSERVER_ROLES_*`/`UN_WEBSERVER_API_KEYS_0_*` (env keys are never written to the config file; a key must be 60–150 characters or Unpackerr exits) and the sidecar sends it as `X-Api-Key`; v1's own web UI also listens on 5656, not proxied, its generated `admin` password and admin key land in `data/config/unpackerr.conf`)
- `mathieu-ryot` — Ryot (media + fitness tracker: movies/shows/books/games/workouts, web UI on 8000, host port 8010; own Postgres 18 sidecar `db` like the official `airtrail` (`user: 1000:1000`, `PGDATA=/data/pgdata`, `data/db/.gitkeep`), Renovate keeps it below 19 since a Postgres major needs a dump/restore; the Ryot image stores nothing on disk (no volume); `SERVER_ADMIN_ACCESS_TOKEN: ${APP_SEED}`, `FRONTEND_URL` from `${DEVICE_DOMAIN_NAME}`, telemetry off; the first account created is admin; TMDb/TVDB/Twitch/Trakt/MAL keys, `USERS_ALLOW_REGISTRATION` and `SERVER_PRO_KEY` are `environment:` settings (Ryot reads them from env only); app_proxy whitelists `/_i/*` (integration webhooks) so Plex (host network) posts to `http://127.0.0.1:8010/_i/<slug>`)
- `mathieu-sofa` — Sofa (self-hosted movie/TV tracker, Trakt/Letterboxd alternative; web UI on 3000, host port 7632 — 3000 is the official `thunderhub`; image runs as `bun` (1000), SQLite + image cache at /data, `data/sofa/.gitkeep`; `BETTER_AUTH_SECRET: ${APP_SEED}`; `BETTER_AUTH_URL: http://${DEVICE_DOMAIN_NAME}:7632` is required: without it Better Auth (NODE_ENV=production) sets `__Secure-` cookies that browsers drop over plain HTTP except on localhost, so login loops back to the login page; `BETTER_AUTH_TRUSTED_ORIGINS: "*"` keeps sign-in working from the IP, Tailscale or a tunnel (Sofa's own guard still checks the request's Host origin); the flow browses by the host's IP for that reason; `TMDB_API_READ_ACCESS_TOKEN` is an `environment:` setting, without it Sofa shows its /setup page; `PROXY_AUTH_ADD: false`: own accounts (first one is admin, registration then closed), and the mobile apps, Plex (`http://127.0.0.1:7632/api/webhooks/<token>`) and Jellyfin/Emby webhooks must reach it; Radarr/Sonarr custom list at `http://mathieu-sofa_server_1:3000/api/lists/<token>`; `CORS_ORIGIN` is an `environment:` setting for a public domain: builds after 0.2.0 reject browser POSTs whose Origin isn't the request URL's origin, `BETTER_AUTH_URL` or `CORS_ORIGIN` (403 `{"error":"Forbidden"}` on every `/rpc` call), and behind a tunnel or proxy the request URL is the plain-HTTP upstream; image pinned to `sha-0de7560` (main) because 0.2.0 resolves Plex episode scrobbles with the episode's TMDB GUID as the show id (TMDB 404, upstream #53); a `sha-` tag fails the tag/version check and Renovate can't upgrade it, so the `# renovate:` annotation is off until upstream releases past 0.2.0: then move back to a semver tag by hand and restore the annotation)
- `mathieu-scrob` — Scrob (self-hosted Trakt alternative: watch history, ratings, lists, synced from Jellyfin/Plex/Emby, web UI on 7330 (Astro frontend proxying the FastAPI backend on 127.0.0.1:7331, both in one image); own Postgres 18 sidecar `db` like Ryot (`user: 1000:1000`, `PGDATA=/data/pgdata`, `data/db/.gitkeep`); runs as root and drops to PUID/PGID 1000 via gosu, data at /app/backend/data; `SECRET_KEY: ${APP_SEED}`, `SERVER_URL` from `${DEVICE_DOMAIN_NAME}` (CORS + email links only, the browser talks to the frontend's `/api/proxy/*`); the first account is admin whatever `ENABLE_REGISTRATIONS` (off by default) says, and since 2.41.0 creating it needs a setup token: `SETUP_TOKEN: ${APP_PASSWORD}` + `deterministicPassword`, instead of a token generated into the logs; `PROXY_AUTH_ADD: false`: own login, and webhooks (`/api/proxy/webhooks/…?api_key=`), API keys (`X-Api-Key`) and the PWA must reach it; Jellyfin posts to `http://mathieu-scrob_server_1:7330/api/proxy/webhooks/…`, Plex (host network) to `http://127.0.0.1:7330/…`; `host.docker.internal:host-gateway` so Plex can be added at `http://host.docker.internal:32400`; TMDB token set by the user in its Settings → General; upstream releases almost daily)
- `mathieu-floppy` — Floppy (Yamtrack fork: tracker for movies/TV/anime/books/comics/games/board games/music/podcasts, Django web UI on 8000, host port 8743 — 8742 is the official `yamtrack`; standard image with SQLite in /floppy/db + a `redis` sidecar (`user: 1000:1000`, upstream's `redis-server` flags: AOF, 256 MB, volatile-lru), not upstream's `-bundled` image (embedded Postgres + Valkey) since SQLite is upstream's default; root-started, drops to PUID/PGID 1000; `SECRET: ${APP_SEED}` (signs CSRF and encrypts saved integration credentials, never change it); backups at /floppy/backups (`data/backups`); `stop_grace_period: 150s` as upstream (celery gets 60 s); metadata works with upstream's shared default keys, so no key setting; `PROXY_AUTH_ADD: false`: own accounts, and webhooks (`/webhook/<service>/<token>`), calendar/RSS feeds and `/api/v1` must reach it; `REGISTRATION` is a True/False `environment:` setting (compose default True so the first account can be made); `URLS` is an `environment:` setting for a tunnel domain: Django's CSRF check rejects an `https://` Origin against the plain-HTTP upstream unless it is trusted; `host.docker.internal:host-gateway` for Plex)
- `mathieu-seek` — Seek (phone-first PWA tracker for shows/films/books, household accounts, per-person Jellyfin webhook; SvelteKit adapter-node on 8100, host port 8102 — 8100 is the official `oak-node`, 8101 `forgejo`; runs as `node` (1000), SQLite + generated secrets at /data, `data/seek/.gitkeep`; upstream publishes only `latest` and `sha-*` tags (no releases), so the image is pinned to a `sha-` tag, no `# renovate:` annotation, and `version` is ours (bump `-patch.N` with each new pin); no `ORIGIN`: adapter-node assumes https without it (plain-HTTP login rejected), and one fixed origin breaks either the LAN or the tunnel, so `PROTOCOL_HEADER`/`HOST_HEADER` are set and an nginx `web` sidecar (the app_proxy target) always sends one clean `X-Forwarded-Proto` (first value of the incoming one, else http; app_proxy may append its own, and adapter-node rejects a comma list) and `X-Forwarded-Host`; no `ADDRESS_HEADER`: adapter-node throws on every route when the named header is missing; `PROXY_AUTH_ADD: false`: own accounts (first one needs the setup code printed in the server log), the PWA and webhooks must reach it; Jellyfin posts straight to `http://mathieu-seek_server_1:8100/webhook/jellyfin/<token>`; `TZ` is an `environment:` setting (default Etc/UTC), Seek's day grouping and stats use the container's local time)
- `mathieu-snug` — Snug (the owner's own app: cozy TV series tracker, next episode in one tap, Jellyfin webhook, PWA; Bun + Hono + SQLite, web UI on 3000, host port 3077; image runs as `bun` (1000), SQLite + image cache + generated auth secret at /data, `data/snug/.gitkeep`; its own repo releases it with release-please (tags `vX.Y.Z`, image tags without `v`), so Renovate opens its PRs like Spotarr; `SNUG_ORIGINS` (better-auth `baseURL` + `trustedOrigins`) defaults to `http://${DEVICE_DOMAIN_NAME}:3077` in compose and is an `environment:` setting where the user lists every address they open Snug with (IP, Tailscale, tunnel domain); a saved setting replaces the default, so it must list umbrel.local too; `PROXY_AUTH_ADD: false`: own accounts (first one is admin, sign-up then closed), the PWA and the webhook must reach it; Jellyfin posts straight to `http://mathieu-snug_server_1:3000/api/webhooks/jellyfin/<token>`)
- `mathieu-crawl4ai` — Crawl4AI (headless-Chromium crawler → Markdown/HTML/screenshot/PDF, REST API + MCP at `/mcp/sse` + playground on 11235; stateless, no volume; `shm_size: 1gb`; `GUNICORN_BIND: 0.0.0.0:11235`: upstream binds `[::]`, and gunicorn exits on hosts without IPv6 in Docker (most Umbrels); `CRAWL4AI_API_TOKEN: ${APP_PASSWORD}` + `deterministicPassword`: upstream's auth gate fails closed on every route but `/health` and the UI shells, and refuses to start on 0.0.0.0 without a token; app_proxy whitelists `/mcp/*` + `/health`; MetaMCP adds it as an SSE server at `http://mathieu-crawl4ai_server_1:11235/mcp/sse` with the token)
- `mathieu-open-notebook` — Open Notebook (NotebookLM alternative: sources → chat, notes, podcasts; Next.js UI on 8502 + FastAPI on 5055 in one `lfnovo/open_notebook` image, host port 8502; SurrealDB v2 sidecar `db` (`user: 1000:1000`, `data/db/.gitkeep`, root/root internal only), Renovate keeps it below 3; `OPEN_NOTEBOOK_ENCRYPTION_KEY: ${APP_SEED}` encrypts the provider keys the user adds in Manage → Models; no `OPEN_NOTEBOOK_PASSWORD`, Umbrel login guards it; nginx `web` sidecar (the app_proxy target) answers `/config` with `{"apiUrl":""}`: otherwise the frontend auto-detects the API at `<host>:5055` (unpublished, and 5055 is the official `overseerr`), the empty value makes the browser call `/api/*` on the same origin, forwarded by Next.js to 5055)
- `mathieu-hermes` — Hermes Agent (Nous Research's agent from the upstream `nousresearch/hermes-agent` image, not Umbrel's `hermes-agent-umbrel` wrapper, whose Chat tab loops on the setup wizard with an API-key provider (umbrel-apps#6179) and whose image lacks the API server (umbrel#2288); the gateway's Webapp on 9119, host port 18791 (18790 is the official `hermes-agent`), in place of the Web Dashboard (`HERMES_DASHBOARD`), deprecated upstream since 0.23 and slated for removal: the Webapp has no env switch, only `webapp.*` in config.yaml, so `hooks/pre-start` writes `data/managed/config.yaml` (`webapp.enabled`, `host: 0.0.0.0`, `port: 9119`, the dashboard's old address) and compose mounts it read-only at `/etc/hermes`, Hermes's managed scope, which wins over the user's `/opt/data/config.yaml` for those keys only; `HERMES_UID`/`HERMES_GID` 1000 remap the image's `hermes` user, data at /opt/data; the username/password provider shared by the dashboard and the Webapp (`HERMES_DASHBOARD_BASIC_AUTH_*`: `admin` / `${APP_PASSWORD}` + `deterministicPassword`, `HERMES_DASHBOARD_BASIC_AUTH_SECRET: ${APP_SEED}` keeps sessions across restarts; the env password always wins over one changed in the UI) with `PROXY_AUTH_ADD: false`, because Hermes Desktop (Settings › Machines › Remote machine) and mobile clients such as Hermex sign in themselves and can't pass the Umbrel login; a 0.0.0.0 bind accepts any Host, so umbrel.local, the IP and a tunnel all work; `HERMES_GATEWAY_BOOTSTRAP_STATE: running` starts the messaging gateway on a fresh volume; OpenAI-compatible API on 8642, not published, `API_SERVER_KEY: ${APP_PASSWORD}`, for apps like Open WebUI at `http://mathieu-hermes_server_1:8642/v1`; provider SDKs such as `fal-client` (image generation, umbrel-apps#5792) are lazy-installed under /opt/data/installs on first use; image tags carry a `v`)
- `mathieu-traccar` — Traccar (GPS tracking server: phones, vehicle trackers, kids' watches; web UI on 8082, host port 8802 — 8082 is the official `pi-hole`; own Postgres 18 sidecar `db` like Ryot (`user: 1000:1000`, `PGDATA=/data/pgdata`, `data/db/.gitkeep`), wired with `CONFIG_USE_ENVIRONMENT_VARIABLES` (`database.url` → `DATABASE_URL`), upstream's alternative to the image's default H2, which upstream doesn't recommend for production; image runs as root, `/opt/traccar/media` (device photos) at `data/media`, `LOGGER_CONSOLE` so logs go to `docker logs`; `PROXY_AUTH_ADD: false`: own accounts (first one is admin, the listing says to turn off Registration), and the Traccar Manager app and Home Assistant's Traccar Server integration must reach it; device ports: Traccar listens on 5000–5500 by default, one port per protocol, and many are official apps' ports, so only six are published: osmand 5155 (Traccar Client, GPSLogger; 5055 is the official `overseerr`), owntracks 5144, gt06 5123 (5023 is the official `home-assistant-fusion-ui`), h02 5013 tcp+udp, teltonika 5027 tcp+udp, watch 5093; `PROTOCOLS_ENABLE` turns the others off and `OSMAND_PORT`/`GT06_PORT` move those two, both only read when Traccar first writes its protocol settings to the database (later edited in its Settings → Protocols, where the user can hand a published port to another protocol))
- `mathieu-picsou` — Picsou (personal finance: bank accounts, brokerage, crypto, net worth; Rust backend serving the React SPA on 8080, host port 8484; upstream's single-container SQLite mode (`DATABASE_URL: sqlite:///data/picsou.db`), no PostgreSQL; image runs as 1000, `/data` holds the db, `.secrets/` (JWT + encryption key generated on first start) and `keys/` (Enable Banking), `data/picsou/.gitkeep`; `APP_NATIVE_SIDECARS` runs the six pure-HTTP bank connectors in-process; the eleven browser-login `*-auth` sidecars (Chromium or Camoufox, a browser only while signing in) are services of the app, upstream's `all-connectors` profile, each pinned to the app's version, `mem_limit: 1g` and `APP_SIDECAR_API_KEY: ${APP_SEED}` shared with `server`, which gets every `*_AUTH_URL` as `http://mathieu-picsou_<service>_1:<port>` (revolut-auth listens on 8002; upstream's bare service names could hit another app on the shared network); Renovate groups all the images under one Picsou PR; revolut-auth runs as 999, so `hooks/pre-start` hands `data/revolut-profiles` to it; no `cap_drop` unlike upstream's compose; setup wizard creates the admin and stores the CORS origins and secure-cookie choice; Picsou resolves its origin from Host / `X-Forwarded-*`, so app_proxy needs nothing; Umbrel login kept, app_proxy whitelists `/mcp`, `/mcp/*`, `/.well-known/*`, `/oauth2/*` for MCP clients (access keys `psk_…` or OAuth), `MCP_PROTOCOL: STREAMABLE` for claude.ai; Enable Banking needs an HTTPS address during its setup)
- `mathieu-vaultwarden` — Vaultwarden (the official `vaultwarden` app's server service as is: `user: 1000:1000`, the `.onion` web-vault patch, `ROCKET_PORT: 8089`, data at `data/vaultwarden`; host port 8189 — 8089 is the official `vaultwarden`; plus a `backup` service, `ttionya/vaultwarden-backup` (rclone + supercronic, runs as root) on the same data folder, since umbrelOS doesn't let an app mount another app's data (custom mounts only take /Home, /External, /Network); the S3 settings (`BACKUP_S3_ENDPOINT`/`_ACCESS_KEY_ID`/`_SECRET_ACCESS_KEY`/`_BUCKET`, `BACKUP_PASSWORD`) are `environment:` settings; until they are all set the wrapper prints which one is missing and sleeps, so a fresh install doesn't crash-loop; it then writes `/tmp/rclone.conf` (`RCLONE_CONFIG`, nothing on disk; provider `Cloudflare` when the endpoint is R2, else `Other`, `no_check_bucket` for keys limited to one bucket) and maps the settings to upstream's `RCLONE_REMOTE_DIR`/`ZIP_PASSWORD`; 7z archives (AES-256, `-mhe=on`), `CRON` and `BACKUP_KEEP_DAYS` are settings with compose defaults; the sqlite backup is upstream's `sqlite3 .backup`, so the data mount is read-write (a WAL database can't be opened on a read-only mount); Renovate tracks `vaultwarden/server`, the backup image is digest-pinned)
- `mathieu-9drive` — 9Drive (several Google Drive accounts + S3 buckets as one file manager, host port 9420; upstream publishes no image, so it uses ert11er's (the requester's) `ghcr.io/ert11er/9drive-backend` and `-frontend`, built from upstream by a GitHub Action, `latest`/commit-sha tags only, amd64 only: pinned `latest@digest`, no `# renovate:` annotation, `version` is ours (bump `-patch.N` with each digest), Renovate groups both images; `web` is the frontend image (nginx, app_proxy target) with its config rewritten by `command:`: upstream's proxies `/api/` to the compose alias `backend`, which on the shared umbrel_main_network could hit another app, so it targets `mathieu-9drive_server_1:4000`; the bundle's API URL is the `/api` default since `VITE_API_URL` was left at `http://localhost:4000` at build; backend runs Prisma migrations at start; MySQL 8.4 sidecar `db` (`user: 1000:1000`, `data/db/.gitkeep`, random root password), Renovate keeps it below 8.5; `JWT_ACCESS_SECRET`/`TOKEN_ENCRYPTION_KEY: ${APP_SEED}`; `PROXY_AUTH_ADD: false`: own accounts (first one is admin), public share links and the upload API must reach it; `ALLOW_REGISTRATION` and `FRONTEND_URL` (share links, Google OAuth return) are `environment:` settings; Google Drive needs the user's own OAuth client, redirect `<address>/api/connected-accounts/google/callback` on an HTTPS domain; its in-app updater (`git pull`) doesn't apply)

## Adding or updating an app

1. Create a folder `mathieu-<name>/` with `umbrel-app.yml` and `docker-compose.yml`.
2. Model the packaging on the official apps (https://github.com/getumbrel/umbrel-apps)
   and, for third-party images, on dennysubke/dennys-umbrel-app-store (a large,
   well-maintained community store with 200+ apps to copy conventions from).
3. Wire it into Renovate: a `# renovate: datasource=docker depName=<image>` line right
   above `version:` in `umbrel-app.yml`, and a
   `{ "matchPackageNames": ["<image>"], "commitMessageTopic": "<Name>" }` entry in
   `renovate.json` `packageRules` (alphabetical by topic). CI (`validate_apps.py`) fails
   when the annotation has no matching rule.
4. Add or update its flow in `.claude/skills/verify-app/flows/<app-id>.yml` and verify it
   end to end with the `verify-app` skill (see "Verifying on a test umbrelOS").
5. Run `python3 .github/scripts/validate_apps.py`, then commit and push. Only commit/push
   when the user asks.

### docker-compose.yml conventions

- Always front the app with an `app_proxy` service:
  ```yaml
  services:
    app_proxy:
      environment:
        APP_HOST: mathieu-<name>_<service>_1   # <app-id>_<service-name>_1
        APP_PORT: <the app's internal port>
    <service>:
      image: <image>@sha256:<digest>           # pin by digest for reproducibility
      restart: on-failure
  ```
- Persist app data under `${APP_DATA_DIR}/data/...`.
  Umbrel owns this path as uid/gid **1000**.
- Shared Umbrel storage is mounted as `${UMBREL_ROOT}/data/storage/downloads:/downloads`.
  Keep that path literally: umbrelOS rewrites it to `${UMBREL_ROOT}/home/Downloads`
  when it patches the compose at install, and older umbrelOS versions still expect
  the old path. Hardcoding `home/Downloads` breaks installs on umbrelOS 1.x — Docker
  creates a root-owned empty dir and the container gets permission denied.
  The *arr containers expose it internally as `/downloads` (root folders
  `/downloads/movies`, `/downloads/shows`); match that container path so file
  paths line up. Mount read-only when the app only needs to read.
- For images that use linuxserver-style `PUID`/`PGID`, set both to `1000` so the
  container's user matches Umbrel's data ownership.
- Set `TZ` to `Etc/UTC` (like the official apps), never a personal timezone.
- **Do not add `cap_drop`, `security_opt: no-new-privileges`, or similar hardening
  flags** unless you have verified the image tolerates them. Many images start as
  root and drop privileges via `gosu`/`su-exec` + `chown`, which needs
  CAP_SETUID/CAP_SETGID/CAP_CHOWN. Dropping caps makes such entrypoints fail and
  the container exits — then `app_proxy` logs `The address '<id>_<svc>_1' cannot
  be found`. Umbrel provides isolation itself; these flags are not expected.

### Headless apps (no web UI)

`app_proxy` **requires** a TCP port to proxy — an app with no listening port
never becomes reachable and the tile can't be opened. The official store's
pattern (see `flaresolverr`) is to add a tiny **status web sidecar** as the
`app_proxy` target and run the headless worker as a separate service: e.g. an
`nginx:alpine` `web` service serving a small static status page (written inline
via `command:`), with `app_proxy` pointing at it and the `server` worker running
alongside. Headless apps that need per-user config (API keys) expose it as
`environment:` settings in `umbrel-app.yml`, filled in from the app's settings in umbrelOS;
document this in the listing.
(This store previously shipped `mathieu-decluttarr` this way; it was removed.)

### Wiring to other apps: left to the user

No auto-wiring. Apps of this store never read another app's API key, token or files, never write
into another app's data, and never run scripts in compose that call APIs or write configs to
connect apps together (no `exports.sh` key grepping, no one-shot `autoconfig`/`init` services).
The user connects apps in each app's own UI, the way upstream intends. (The official
Radarr/Sonarr/Lidarr/Prowlarr wire themselves through `getumbrel/media-app-configurator`; that's
theirs, not ours.)

- In the listing's setup instructions, say where to connect each app and give the address of the
  Umbrel App Store app (`http://radarr_server_1:7878`) and where its API key is.
- An app with no UI for it (headless, env-only: Labelarr, Unpackerr) exposes the
  settings as `environment:` in `umbrel-app.yml`. umbreld only injects the values the user
  saved (`default:` just pre-fills the form), so keep a working default in compose (a URL,
  `USE_RADARR: "false"`); a saved setting overrides it.
- A static seeded config file (Soularr's config.ini, cross-seed's config.js) may carry Umbrel
  hostnames as defaults, but never keys.
- umbrelOS's settings form can't copy text from a listing: never make the user type an Umbrel
  address. In settings, the Umbrel URL is the compose default (and the manifest `default:`, shown
  as placeholder), so only the key is pasted; an app that needs no key and must stay off until
  chosen gets a one-option `options:` picker. For apps configured in their own UI, the listing
  links the README's "Connecting apps" table (addresses to copy); keep that table up to date.

Cross-app networking works via `<other-app-id>_<service>_1` hostnames (e.g.
`radarr_server_1:7878`, `sonarr_server_1:8989`) — the official *arr apps rely on
this too.

### umbrel-app.yml conventions

- Every manifest declares `storage:` / `dataRoot: data` right after `id:`. This is
  the umbrelOS 2.0 opt-in that lets users move an app's data to external storage,
  and it makes umbrelOS create the `${APP_DATA_DIR}/data/...` bind-mount sources
  before start. That does not make them writable for an image that runs as 1000
  (Maintainerr, slskd, Posterizarr): ship a `data/<dir>/.gitkeep` so the folder
  exists, owned by 1000, from install.
- `folderAccess:` (optional) declares user-pickable folders in the umbrelOS 2.0 UI.
  Not needed for a plain `/downloads` mount — umbrelOS auto-generates a slot for any
  compose mount under Downloads. Add it only for extra folders or a custom note.
- `environment:` (optional) exposes env vars users can edit from the app settings UI.
- App updates only copy `docker-compose.yml`, `exports.sh`, `*.template`, `torrc`,
  `hooks` and `umbrel-app.yml` — any other shipped file (scripts, `data/…`) is
  only laid down at install and never refreshed or overwritten afterwards.
- When a change needs to reach existing installs, bump `version` with a `-patch.N`
  suffix (e.g. `0.26.0-patch.1`) — Renovate replaces the whole string on the next
  image bump. Any image change (a sidecar digest like `nginx:alpine`, a
  `latest@digest` refresh) needs one: CI fails a PR that changes an app's images
  and leaves its `version` as it was.

- `id` must equal the folder name and start with `mathieu-`.
- Pick a real `icon` URL and, ideally, `gallery` images.
- Gallery images live **in this repo** as `<app-id>/gallery-N.jpg`, **1440×900 JPG**,
  referenced by their `raw.githubusercontent.com/.../master/<app-id>/gallery-N.jpg`
  URL — never hotlink upstream (URLs move, Git LFS / hashed site assets break).
  Source them from upstream screenshots (README, docs site), or, when there are
  none, from the `verify-app` flow's screenshots of the set-up app. Resize to
  1440 wide, then crop the top 900 px or pad with the edge colour. Use
  `gallery: []` only when the app has no UI worth showing (headless, MCP-only).
- The `icon.png` **must have a solid (non-transparent) background** — a
  transparent icon shows the tile background through its corners on umbrelOS and
  looks broken. If the upstream logo has alpha, composite it onto a solid
  background (e.g. dark slate `#23262F`) before committing:
  ```sh
  python3 - <<'PY'
  from PIL import Image
  fg = Image.open("mathieu-<name>/icon.png").convert("RGBA")
  bg = Image.new("RGBA", fg.size, (35, 38, 47, 255))
  bg.alpha_composite(fg)
  bg.convert("RGB").save("mathieu-<name>/icon.png", "PNG")
  PY
  ```
- Declare `permissions` the app needs (e.g. `STORAGE_DOWNLOADS`). For hardware
  transcoding declare `GPU`: umbrelOS adds the DRI/NVIDIA devices and the
  render/video groups when the host has a GPU. Never map `/dev/dri` in `devices:`,
  umbrelOS 2.0 strips it and older versions fail to start without a GPU.
- `port` is the **host** port Umbrel binds for the app — it must be unique across
  installed apps, including the official store's (CI only checks this store's own), and not a system port. **Never use 80/443** (taken by umbrelOS →
  install fails with `failed to bind host port ... address already in use`). Pick
  a free high port; it's independent of the container's internal `APP_PORT`.

## Home screen widgets

umbrelOS shows up to 3 widgets on its home screen. An app declares them under `widgets:` in
`umbrel-app.yml` (`id`, `type`, `refresh`, `endpoint: "<service>:<port>/<path>"`, `example` for the
picker). umbreld resolves `<service>` to the container IP of `<app-id>_<service>_1` and fetches the
JSON directly from the host: no app_proxy, no Umbrel login, the container's internal port.

- The JSON must carry `refresh` as a string (`"2m"`): umbreld parses it with `ms()` and fails the
  widget without it, and it, not the manifest's, sets the polling interval. umbrelOS renders the
  manifest's `type` and uses the response's `link` (a path on the app's own URL).
- None of this store's apps answer in that format, so this store builds its own, in `packages/`
  (Bun workspaces, one `Dockerfile` with `PACKAGE` as build arg):
  - `core/`: shared code, imported as `@mathieu/core/<module>`: HTTP, formatting, env, and the
    umbrelOS widget protocol (`widget.ts`: widget types and the handler that serves them).
  - `widgets/` → `ghcr.io/mathieuletyrant/umbrel-widgets`: the server of the store's app widgets.
    An app adds a `widget` service with that image and `WIDGET_APP=<app>`; each app's widgets are
    `src/apps/<app>.ts`, registered in `src/apps/index.ts`.
  - Tests live next to each package, in `<package>/test/`.
- A failing app answers with the widget's `fallback` over HTTP 200 (an HTTP error makes umbrelOS
  show an error), and calls to the app time out after 3 s (umbreld has no timeout).
- Read keys from `${APP_PASSWORD}` or a setting the user fills in. Never a key copied by hand into
  the compose, never another app's files.
- The `Packages` workflow runs `bun run typecheck` and `bun test` on every push, and publishes each
  image the first time its version from `packages/<package>/package.json` is pushed, from any
  branch. Published versions are never overwritten: bump the version to ship a change.
- Renovate ignores the store's own images (`ghcr.io/mathieuletyrant/**`, except Spotarr and Snug: their own
  repos release them, so Renovate opens its PRs like any upstream app): the PR that bumps a
  package's version also pins the new digest (the run summary prints it) in every app using that
  image, with a `-patch.N` bump. `validate_apps.py` fails an app whose own-image tag differs from
  its package's version (each `package.json` names its `image`).
- Verify with a `widget: <id>` flow step, then a `see` of what the widget renders on the home screen.

## Verifying an image tag before publishing (avoid "manifest unknown")

Docker image tags often differ from GitHub *release* tags (e.g. release
`v1.3.17` but image tag `1.3.17` with no `v`). Always confirm the exact tag and
grab its digest before committing:

```sh
REPO=mescon/healarr        # owner/name on ghcr.io
TAG=1.3.17
token=$(curl -s "https://ghcr.io/token?scope=repository:$REPO:pull" \
  | sed -E 's/.*"token":"([^"]+)".*/\1/')
# list tags
curl -s -H "Authorization: Bearer $token" \
  "https://ghcr.io/v2/$REPO/tags/list" | tr ',' '\n'
# confirm tag + get the digest to pin
curl -sI -H "Authorization: Bearer $token" \
  -H "Accept: application/vnd.oci.image.index.v1+json" \
  "https://ghcr.io/v2/$REPO/manifests/$TAG" \
  | tr -d '\r' | awk -F': ' 'tolower($1)=="docker-content-digest"{print $2}'
```

A wrong tag surfaces on the Umbrel host as
`Error: (HTTP code 404) unexpected - manifest unknown` during install.

## Verifying on a test umbrelOS

The `verify-app` skill (`.claude/skills/verify-app/`) runs umbrelOS in Docker, publishes the
working tree as this store, installs an app, runs its first-run setup in Chromium and
writes a proof screenshot:

```sh
node .claude/skills/verify-app/scripts/verify.mjs run mathieu-<name>   # or --changed / --all
```

Each app has a committed flow in `.claude/skills/verify-app/flows/<app-id>.yml` (apps it
needs, log patterns, browser steps). Keep it in sync with the app: a new app gets a flow,
a change that alters the UI or setup updates it. `SKILL.md` documents the format and the
failure triage.

## Automated updates

Renovate (`renovate.json`) opens one PR per image bump, with the manifest `version:` bumped
alongside. It runs in this repo's `Renovate` workflow, as the `mathieu-release` GitHub App (key in
the `RELEASE_APP_PRIVATE_KEY` secret), not the hosted Mend app: hourly, and at once when a release of
one of the owner's own apps (quai-app's `release` workflow) sends `image-published` after pushing
its images. Run it by hand from Actions → Renovate → Run workflow. Digest-only updates (a rebuild of the same tag:
hotio, nginx, postgres sidecars) only come on the 1st of the month, and Renovate leaves their
branch alone the rest of the month, so the `-patch.N` bump pushed on it isn't wiped by the next
rebuild. Nothing auto-merges: a Claude routine fires
on each `renovate/*` PR and runs the `verify-app-and-merge` skill (changelog →
`releaseNotes` → `verify-app` with the proof on the PR → fix and re-verify → merge
verified patch/minor bumps, one comment on the rest). Run it by hand with
`/verify-app-and-merge <pr>`. The routine's cloud environment is prepared by
`.claude/skills/verify-app/scripts/setup-cloud.sh` (its setup script) and checked by
`verify.mjs doctor`.

## Testing changes on Umbrel

The store polls for git updates periodically. To force a refresh immediately,
remove and re-add the community store in umbrelOS, then install the app. Useful
host-side debugging:

- `journalctl -u umbrel*` — install/repo-sync errors
- `docker logs mathieu-<name>_<service>_1` — the app container's own logs
- `app_proxy` "address cannot be found" == the service container crashed/exited

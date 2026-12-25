---
title: Docker self-hosting
description: Run Sampler Hub, a custom iroh relay, and Opera web with Docker Compose.
---

You can self-host Sampler Hub on its own, or combine it with a custom [iroh relay](/docs/advanced/custom-relay/) and the Opera web interface using the Compose stack in the [Sampler Hub repository](https://github.com/MaestroAI-Company/sampler-hub/tree/main/docker).

The stack is modular through Docker Compose profiles:

| Service | Profile | Image | Purpose |
| --- | --- | --- | --- |
| `sampler-hub` | default (always on) | `ghcr.io/maestroai-company/sampler-hub:latest` | Encrypted sync, profiles, local models |
| `iroh-relay` | `relay` | `n0computer/iroh-relay:v1.3.0` | Self-hosted relay for NAT traversal and browsers |
| `opera-web` | `web` | `ghcr.io/maestroai-company/opera-web:latest` | Browser client served by Nginx |
| `caddy` | `relay`, `web` | `caddy:2-alpine` | Automatic HTTPS reverse proxy on ports 80 and 443 |

## Prepare the Compose directory

Download or clone the `docker/` directory from `sampler-hub` and create your `.env` file:

```sh
git clone --depth 1 https://github.com/MaestroAI-Company/sampler-hub.git
cd sampler-hub/docker
cp .env.example .env
```

Leave inactive domain variables commented out in `.env` so Caddy only requests certificates for the services you actually enable.

## 1. Sampler Hub alone

The default `sampler-hub` service runs with no profile flags. It uses `network_mode: host` so mDNS (**Sampler Hubs nearby** on the local network) and direct UDP iroh connections work without port-mapping issues, and sets `SAMPLER_HUB_NO_UPDATE_CHECK=1` because container updates are handled by pulling a new image.

Start the hub:

```sh
docker compose up -d
```

### Data directory and permissions

By default, state is stored in the named Docker volume `sampler_hub_data`, mounted at `/data` inside the container.

If you prefer a host bind mount, set `SAMPLER_HUB_DATA_DIR` in `.env` (for example `SAMPLER_HUB_DATA_DIR=/srv/sampler-hub/data`). Because the container runs as non-root UID/GID `10001`, create and chown the directory before starting:

```sh
sudo mkdir -p /srv/sampler-hub/data
sudo chown -R 10001:10001 /srv/sampler-hub/data
```

### Pair a device

Print a one-time QR code and 8-character pairing code from the running container:

```sh
docker compose exec sampler-hub sampler-hub --data-dir /data pair
```

On the same local network, Opera devices can also sign into an existing profile from **Sampler Hubs nearby** using the profile password. See [Sampler Hub](/docs/install/hub/) for pairing and profile details.

## 2. Add a custom iroh relay

Enable the `relay` profile to run `iroh-relay` 1.3 alongside `caddy` for automatic HTTPS.

1. Point a DNS record (for example `relay.example.com`) at your server and open ports `80` and `443` (including `443/udp`).
2. Set `RELAY_DOMAIN=relay.example.com` in `.env`. Keep `OPERA_DOMAIN` commented out if you are not running Opera web.
3. Start the hub and relay:

   ```sh
   docker compose --profile relay up -d
   ```

4. Tell Sampler Hub to use your relay by creating `config.toml` inside the `/data` volume (or your `SAMPLER_HUB_DATA_DIR` host directory):

   ```toml
   relays = ["https://relay.example.com/"]
   ```

   With a named volume, you can write it directly through the container:

   ```sh
   docker compose exec -T sampler-hub sh -c 'printf "relays = [\"https://relay.example.com/\"]\n" > /data/config.toml'
   ```

5. Restart `sampler-hub` to apply the change:

   ```sh
   docker compose restart sampler-hub
   ```

:::note
Even with a self-hosted `iroh-relay`, clients and hubs still use the public n0 discovery and home relay lookup to map a hub key to its relay URL. Relayed session traffic flows through your self-hosted relay.
:::

## 3. Add Opera web

Enable the `web` profile to serve the Opera browser build, or combine `--profile relay --profile web` to run both together.

:::danger
Whoever operates or serves `opera-web` controls the JavaScript executed in the browser and could read profile keys or secrets entered during a browser session. Only use a self-hosted web instance operated by someone you trust completely. For untrusted or shared deployments, use the native Opera apps on Android, iOS, or desktop instead.
:::

1. Give each active service its own distinct subdomain (for example `OPERA_DOMAIN=opera.example.com` and, if using the relay, `RELAY_DOMAIN=relay.example.com`). Leave `RELAY_DOMAIN` unset if you only enable `--profile web`.
2. Optionally configure runtime settings in `.env` (served dynamically at `/config.json` and `/.well-known/assetlinks.json`):
   - `OPERA_GOOGLE_WEB_CLIENT_ID`: custom Google OAuth web client ID for [Google Drive sync](/docs/advanced/google-drive/).
   - `OPERA_SHARE_INSTANCE_URL`: default [PrivateBin instance](/docs/advanced/privatebin/) URL for shared conversations when the user has not set one in Opera.
   - `OPERA_ANDROID_ASSETLINKS_SHA256`: leave empty to keep the official Opera Android fingerprints bundled in `/.well-known/assetlinks.json` (so Android passkeys and app links work out of the box), set comma-separated uppercase colon-hex SHA-256 fingerprints (for example `AA:BB:...:FF`) to override for custom builds, or set `none` to disable `/.well-known/assetlinks.json`.
3. Start the stack:

   ```sh
   # Opera web with the hub (uses public relays unless --profile relay is added)
   docker compose --profile web up -d

   # Full stack: Sampler Hub + custom iroh relay + Opera web + Caddy
   docker compose --profile relay --profile web up -d
   ```

## GPU acceleration for local models

Without an override file, `sampler-hub` runs `llama.cpp` on CPU and skips downloading GPU builds. To enable GPU acceleration for local models, pass the matching override file alongside `docker-compose.yml`:

| GPU vendor | Override file | Requirements |
| --- | --- | --- |
| CPU (default) | none | Works on any x86_64 or arm64 host |
| NVIDIA | `compose.nvidia.yml` | NVIDIA driver + NVIDIA Container Toolkit on the host |
| AMD | `compose.amd.yml` | `/dev/dri` (uses Vulkan Mesa RADV, no `/dev/kfd` or ROCm needed) |
| Intel / other Vulkan | `compose.vulkan.yml` | `/dev/dri` with host render group access |

For `compose.amd.yml` and `compose.vulkan.yml`, set `RENDER_GID` in `.env` so the non-root container (`UID 10001`) can open `/dev/dri/renderD*`:

```sh
echo "RENDER_GID=$(getent group render | cut -d: -f3)" >> .env
```

Start with the override file included in every `docker compose` command:

```sh
# NVIDIA
docker compose -f docker-compose.yml -f compose.nvidia.yml up -d

# AMD (Vulkan RADV) with relay and web
docker compose -f docker-compose.yml -f compose.amd.yml --profile relay --profile web up -d

# Generic Vulkan
docker compose -f docker-compose.yml -f compose.vulkan.yml up -d
```

## External reverse proxy

If Traefik, Nginx Proxy Manager, or another reverse proxy already owns ports `80` and `443`, prevent Caddy from starting by scaling it to `0` (or listing only the backend services):

```sh
docker compose --profile relay --profile web up -d --scale caddy=0
```

Attach your reverse proxy to the Compose network and forward HTTPS traffic to the internal container ports:

- **`iroh-relay:3340`**: requires HTTP/1.1 WebSocket upgrade headers (`Upgrade` and `Connection: upgrade`) and long read/send timeouts (for example `1h`) with response buffering disabled.
- **`opera-web:80`**: standard HTTP upstream on port `80`.

`sampler-hub` itself uses `network_mode: host` and communicates over iroh QUIC/UDP or the relay rather than through the reverse proxy.

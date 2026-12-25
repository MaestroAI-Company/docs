---
title: Custom iroh relay
description: Host your own iroh relay and make Sampler Hub and your devices use it instead of the public n0 relays.
---

Devices reach Sampler Hub through [iroh](https://github.com/n0-computer/iroh). They connect directly when they can and fall back to a **relay** otherwise, for example behind a strict NAT or on mobile data. Opera in a browser always goes through a relay.

By default the hub uses the public relays run by n0, the company behind iroh. You can run your own relay instead.

## How relays work

- A relay forwards traffic between devices that cannot reach each other directly. Connections are encrypted end to end, so the relay only sees encrypted traffic.
- The hub publishes its current relay through iroh address lookup, and devices use it to find the hub.
- Pairing links and QR codes contain the hub relay.

## Why use your own relay

- **Data control**: relayed traffic goes through a server you run instead of a third party.
- **Latency**: a relay close to your devices shortens relayed connections.
- **Availability**: your hub does not depend on the public relays.

:::note
Devices keep the public n0 relay as their own home relay and still use n0 address lookup to find the hub's relay URL. Only your traffic to the hub goes through your relay.
:::

## Host a relay

You need a server reachable from the internet and a domain name pointing to it, for example `relay.example.com`. The relay must be served over HTTPS with a valid certificate, because browsers only reach the hub through it.

To run `iroh-relay` in Docker alongside Sampler Hub and automatic HTTPS, see [Docker self-hosting](/docs/install/docker/).

### Install

Sampler Hub uses iroh 1.3, so use `iroh-relay` 1.3.0 or a later 1.x release. The [iroh releases](https://github.com/n0-computer/iroh/releases) ship prebuilt binaries. On a 64-bit Raspberry Pi:

```sh
cd ~
curl -fsSLO https://github.com/n0-computer/iroh/releases/download/v1.3.0/iroh-relay-v1.3.0-aarch64-unknown-linux-gnu.tar.gz
tar -xzf iroh-relay-v1.3.0-aarch64-unknown-linux-gnu.tar.gz
sudo mv iroh-relay /usr/local/bin/
```

Replace `aarch64` with `x86_64` on a PC.

### Configure

The simplest setup puts the relay behind nginx, which handles HTTPS. Create `/etc/iroh-relay/config.toml`:

```toml
http_bind_addr = "127.0.0.1:3340"
enable_metrics = false
```

If nginx runs on another machine, use `0.0.0.0:3340` and allow only that machine to reach port 3340 in your firewall.

Then add a site to nginx. Relayed traffic is a WebSocket, so forward the upgrade headers and keep idle connections open:

```nginx
server {
    listen 443 ssl;
    server_name relay.example.com;
    # ssl_certificate and ssl_certificate_key as for your other sites

    location / {
        proxy_pass http://127.0.0.1:3340;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 1h;
        proxy_send_timeout 1h;
        proxy_buffering off;
    }
}
```

Only nginx needs ports 80 and 443 open. The relay's port stays local.

:::tip
Without nginx, `iroh-relay` can handle HTTPS itself with Let's Encrypt, and also run QUIC address discovery on UDP port 7842, which helps devices connect directly. See the `[tls]` options in the [iroh-relay documentation](https://github.com/n0-computer/iroh/tree/main/iroh-relay).
:::

### Run

Create `/etc/systemd/system/iroh-relay.service`:

```ini
[Unit]
Description=iroh relay
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/iroh-relay --config-path /etc/iroh-relay/config.toml
DynamicUser=yes
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Then run `sudo systemctl enable --now iroh-relay`. Once it runs, `https://relay.example.com/` should open in a browser.

:::caution
The relay accepts every endpoint. Restricting access is not supported by Sampler Hub and Opera. Relayed traffic stays end-to-end encrypted either way.
:::

## Select the relay in Sampler Hub

1. Create `config.toml` in the hub data directory, or edit it if it exists:

   ```toml
   relays = ["https://relay.example.com/"]
   ```

   Use the public HTTPS address, the one that opens in a browser.

2. Restart the hub with `sampler-hub service stop` then `sampler-hub service start`.
3. The hub log shows `using custom relays https://relay.example.com/`. On Linux, read it with `journalctl --user -u maestroai-sampler-hub`, or `journalctl -b | grep sampler` if that finds nothing.

To go back to the public n0 relays, remove the `relays` line and restart the hub.

| OS | Data directory |
| --- | --- |
| Windows | `%LOCALAPPDATA%\MaestroAI-Company\Sampler-Hub\data` |
| macOS | `~/Library/Application Support/company.MaestroAI-Company.Sampler-Hub` |
| Linux | `~/.local/share/sampler-hub` |

If the hub runs with `--data-dir`, use that directory instead.

## What happens to your devices

- **New devices** get the relay in the pairing link or QR code.
- **Already paired devices** keep working. They find the hub through address lookup, and Opera saves the new relay for the next connections.
- **Passkeys** store short custom relay hostnames (up to 31 characters) directly inside the credential handle; longer relays are found through iroh address lookup.
- **Moving again**, to another relay or back to the public ones, works the same way. You never need to pair again.

While the hub uses a custom relay, **Settings → Sampler Hub** in Opera shows it in a **Custom relay** card.

## Check the connection

On your own network, devices connect directly and do not use the relay. To test it, open Opera on a phone on mobile data, or in a browser, which always goes through the relay.

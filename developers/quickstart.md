---
title: Developer Quickstart
description: Build third-party apps that connect to a Sampler Hub using Rust, TypeScript, Python, Kotlin or Swift.
---

Sampler lets third-party apps use a user's local AI models (`providers`), execute MCP tools (`mcp_use`), or store lightweight end-to-end encrypted state (`app`) through their Sampler Hub.

Both `sampler-hub-proto` and `sampler-hub-client` are licensed under **MPL-2.0**.

## Available SDKs

| Language | Package / Location | Transport |
| --- | --- | --- |
| Rust | `crates/sampler-hub-client` (crates.io ready) | Direct QUIC + relays + LAN mDNS |
| TypeScript / Web | `sdk/js` (`@maestroai/sampler-client`, WASM) | iroh relays (WebSocket) |
| Python | `sdk/python` (`sampler-client`, UniFFI) | Direct QUIC + relays + LAN mDNS |
| Kotlin / Swift | Generated via `uniffi-bindgen` | Direct QUIC + relays + LAN mDNS |

## Choose the smallest scopes

Request only what your app needs during `sampler/pair/2` pairing. The user sees every requested scope and can uncheck any of them before approving.

- `providers`: call local `llama.cpp`, Ollama, or LM Studio on the hub.
- `mcp_use`: execute the profile's MCP tools (without installing/removing servers).
- `app`: sync encrypted records in `app:<app_id>` and `app:<app_id>:*` (1 MiB/record, 50 MiB/app).
- `sync`, `secrets`, `mcp`: Opera data, cloud API keys, and MCP server management (ask only if your app truly needs them).
- `admin`: **blocked** for `kind = "client"`.

:::tip
Always pass a stable reverse-DNS `app_id` (such as `com.example.notes`) when requesting the `app` scope.
:::

## Browser authorization (`/authorize`)

Prefer the browser `/authorize` flow over manual pairing codes when your app can open the user's Opera web instance — it lets the user unlock an admin profile, review scopes, and bind your client in one step.

Both `/authorize` and `sampler/pair/2` also accept an optional `icon` field (inline `data:image/png;base64,...` or `data:image/webp;base64,...` data URI <= 16 KiB decoded; SVG and remote URLs are rejected).

### TypeScript / Web

```ts
import init, { WebHubClient } from "@maestroai/sampler-client";
import { authorizeWithPopup } from "@maestroai/sampler-client/authorize";

await init();
const client = new WebHubClient(crypto.getRandomValues(new Uint8Array(32)));

const result = await authorizeWithPopup({
  operaUrl: "https://app.opera.example",
  name: "My Web App",
  kind: "client",
  appId: "com.example.webapp",
  scopes: ["providers", "app"],
  deviceId: client.deviceId(),
});
```

### Python

```python
import asyncio, os
from sampler_client import HubClient, authorize

async def main():
    client = HubClient(os.urandom(32))
    result = await authorize(
        opera_url="https://app.opera.example",
        client=client,
        name="Python Example",
        kind="client",
        app_id="com.example.python",
        scopes=["providers", "app"],
    )
    print(result.scopes)

asyncio.run(main())
```

## Manual pairing (`sampler/pair/2`)

## Rust example

See `crates/sampler-hub-client/examples/third_party_app.rs` in the `sampler-hub` repository:

```rust
let paired = client
    .pair_v2_with_code(
        code,
        "Notes Example".into(),
        "client".into(),
        None,
        Some("com.example.notes".into()),
        vec!["providers".into(), "app".into()],
        None,
    )
    .await?;

let status = client.status(paired.hub.clone()).await?;
println!("Granted: {:?}", paired.scopes);
println!("Protocols: {:?}", status.protocols);
```

## Web / TypeScript (WASM)

```ts
import init, { WebHubClient } from "@maestroai/sampler-client";

await init();
const client = new WebHubClient(crypto.getRandomValues(new Uint8Array(32)));

const { hub, scopes } = await client.pairV2WithCode(
  "ABCD-EFGH",
  "My Web App",
  "client",
  "com.example.webapp",
  ["providers", "app"],
  null,
);
```

## Python

```python
import asyncio, os
from sampler_client import HubClient

async def main():
    client = HubClient(os.urandom(32))
    paired = await client.pair_v2_with_code(
        code="ABCD-EFGH",
        device_name="Python Example",
        kind="client",
        machine=None,
        app_id="com.example.python",
        scopes=["providers", "app"],
        icon=None,
    )
    print(paired.scopes)

asyncio.run(main())
```

## Next steps

:::tip
`SyncRecord.updated_at` is **Unix milliseconds** (e.g. `Date.now()` in TypeScript or `int(time.time() * 1000)` in Python). Approving a `pair/2` request automatically binds the client to the approving profile, so you can use granted scopes immediately without prompting for a profile password.
:::

- Read the full [Sampler Protocol](/docs/reference/protocol/) specification.
- Test pairing locally with `sampler-hub pair` — the CLI prompts you to approve or narrow requested scopes when a `pair/2` client connects.

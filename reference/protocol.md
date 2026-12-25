---
title: Sampler Protocol
description: Wire specification, ALPN versioning, scopes, cryptography and test vectors for Sampler Hub.
---

Sampler is an end-to-end encrypted P2P protocol built on [iroh](https://github.com/n0-computer/iroh) QUIC streams. It lets Opera and third-party clients talk to a Sampler Hub without exposing HTTP ports.

## Transport and discovery

- **Transport**: iroh QUIC (`Endpoint`), authenticated by each peer's Ed25519 `EndpointId`.
- **LAN discovery**: mDNS service `_sampler-hub._udp.local.` (controlled by `HubSettings.lan_discovery`).
- **Relays**: direct connections are preferred; configured iroh relays (or public n0 relays when none are configured) are used as fallback.
- **Close code**: `401` (`UNAUTHORIZED`) when a device is unknown, removed, or missing the required scope.

## Framing

Every request/response message on a bidirectional QUIC stream is framed as:

```text
[length: u32 big-endian][payload: UTF-8 JSON bytes]
```

- Maximum frame size: `32 MiB` (`33_554_432` bytes).
- EOF before reading the 4-byte length prefix means end of stream.
- EOF inside a payload is a protocol error.

## Versioning and compatibility

- Each protocol is versioned independently by its ALPN string (`sampler/<name>/<version>`).
- Adding optional fields (`#[serde(default)]`) to existing messages is backwards-compatible.
- Breaking changes bump the ALPN version while keeping the previous ALPN active during migration (for example `sampler/pair/1` and `sampler/pair/2`).
- After pairing, `HubResponse::Hello` returns `protocols: string[]` listing every ALPN the hub accepts. Older hubs omit the field.

## ALPN reference

| ALPN | Access | Purpose |
| --- | --- | --- |
| `sampler/ping/0` | Public | Echo reachability check |
| `sampler/pair/1` | Public | Legacy one-time pairing (default scopes from `kind`) |
| `sampler/pair/2` | Public | Scoped pairing with user approval (`PairV2Request` / `PairV2Response`) |
| `sampler/hub/1` | Paired | `Hello` (name, version, `protocols`, relays, model options), `Devices`, `Rename`, `Unpair` |
| `sampler/providers/1` | `providers` or `mcp_use` | List and proxy local LLMs (`providers`) or profile MCP tools (`mcp_use`) |
| `sampler/sync/2` | `sync` or `app` | Encrypted push/pull/watch for Opera data (`sync`) or isolated `app:<app_id>:*` collections (`app`) |
| `sampler/secrets/2` | `secrets` | Encrypted `providers` secrets collection and single-holder leases |
| `sampler/profiles/1` | Paired | List, create, unlock, rename, password change, device link, passkeys |
| `sampler/login/1` | Public | Unpaired device sign-in (password or WebAuthn passkey) |
| `sampler/admin/1` | `admin` + admin profile | Invites, `pair/2` approvals (`pair_watch`, `pair_approve`, `pair_deny`), settings, updates, device/profile/MCP management |
| `sampler/models/1` | `admin` + admin profile | llama.cpp catalog, download, cancel, delete, status |
| `sampler/mcp/1` | `mcp` | Install, configure, start, stop, remove the profile's own MCP servers |
| `sampler/logs/1` | `admin` + admin profile | Recent hub log lines |

:::note
`admin`-only ALPNs require both the `admin` scope on the device and an `admin` role on its bound profile.
:::

## Scopes and device kinds

| Scope | What it grants |
| --- | --- |
| `providers` | Local LLM inference (`llama.cpp`, Ollama, LM Studio) |
| `mcp_use` | Execute the profile's MCP tools through `sampler/providers/1` (`mcp:*` providers) |
| `app` | Isolated lightweight E2E sync in `app:<app_id>` and `app:<app_id>:*` |
| `sync` | Read/write Opera collections (`conversations`, `messages`, `blobs`, `settings`) |
| `secrets` | Read/write encrypted cloud provider credentials (`providers` collection) |
| `mcp` | Install, configure and manage the profile's MCP servers |
| `admin` | Hub administration (never allowed for `kind = "client"`) |

| Device `kind` | Default scopes (`pair/1`) | Allowed requestable scopes (`pair/2`) |
| --- | --- | --- |
| `phone`, `desktop` | `sync`, `secrets`, `providers`, `mcp_use`, `mcp`, `admin` | All 7 scopes |
| `web` | `sync`, `secrets`, `providers`, `mcp_use`, `admin` | All except `mcp` (also accepts `app`) |
| `client` | `providers`, `app` | `providers`, `mcp_use`, `app`, `sync`, `secrets`, `mcp` (never `admin`) |

### `app` scope isolation and quotas

- `app_id` must match `^[A-Za-z0-9][A-Za-z0-9._-]{0,127}$` and must not contain `..`.
- Valid collections are `app:<app_id>` and `app:<app_id>:<suffix>` where `<suffix>` is 1–64 chars from `[A-Za-z0-9._:-]`.
- Maximum single plaintext record payload: **1 MiB** (`1_048_576` bytes); the hub enforces a wire limit of `floor(1 MiB * 4 / 3) + 4096` bytes to account for `"o1:"`, XChaCha20-Poly1305, and base64 overhead.
- Maximum total stored payload per `(profile, app_id)`: **50 MiB** (`52_428_800` bytes). Updates subtract existing row bytes for the same `(profile, collection, id)`, and batches containing only tombstones (`deleted: true`) bypass the total quota check so apps at 50 MiB can still delete records.
- `updated_at` in `SyncRecord` is **Unix milliseconds**.
- Isolated `app` key derivation:

```text
app_key = HKDF-SHA256(ikm = profile_key, salt = "", info = "opera-app-key-1\0" || app_id)[0..32]
```

Clients granted only `app` (without `sync` or `secrets`) receive this derived `app_key` instead of the master `profile_key`.
- Devices paired with `pair/2` set `custom_scopes: true`, so hub restarts and profile binding never overwrite their approved scopes.

## Scoped pairing (`sampler/pair/2`)

1. The client resolves an invite code (via `sampler/invite/1`, Argon2id-derived key) or scans an `opera://hub/pair?h=<base64url>#<secret>` link.
2. The client opens `sampler/pair/2` and sends `PairV2Request`:

```json
{
  "secret": "00112233445566778899aabbccddeeff",
  "name": "Notes App",
  "kind": "client",
  "app_id": "com.example.notes",
  "scopes": ["providers", "app"]
}
```

3. The hub checks the secret immediately (returning `invalid` or `expired` without prompting).
4. Requested scopes are filtered against the `kind` ceiling (stripping `admin` for `client`). If `app` is requested without a valid `app_id`, the hub rejects with `invalid_scope`.
5. The hub waits for approval via `AdminRequest::PairWatch` / `PairApprove` / `PairDeny` (Opera UI) or `sampler-hub pair` (CLI). Approvers may narrow the scope list, never expand it. Approving via `AdminRequest::PairApprove` (or `sampler-hub pair`) automatically binds the client to the approving profile (first admin profile in CLI mode), so third-party clients can immediately use their granted scopes without prompting for the profile password. The hub caps concurrent pending pair prompts at `8` (FIFO queue) to prevent prompt flooding.
6. The hub returns `PairV2Response`:

```json
{ "result": "paired", "hub_name": "home", "scopes": ["providers", "app"] }
```

Possible rejection reasons: `invalid`, `expired`, `denied`, `invalid_scope`.

## Browser OAuth-style login flow (`/authorize`)

Instead of copying a pairing code, a third-party app can open the user's Opera web instance at:

```text
https://<opera-instance>/authorize#<base64url(JSON)>
```

Payload fields: `{ name, kind, appId?, icon?, scopes, deviceId, port?, origin?, state }`.

1. If no profile is unlocked in the browser, Opera prompts the user to unlock a profile on the hub right inside `/authorize`. Authorizing requires an **admin** profile (`member` profiles are rejected cleanly with `admin_required` guidance).
2. Opera displays a consent screen with toggleable scope checkboxes (`admin` is stripped for `kind = "client"`), and displays `payload.origin` when present.
3. On confirmation, Opera calls `AdminRequest::AuthorizeDevice` directly on the paired hub (no HTTP server required on the hub) and binds the client to the approving admin's profile with `custom_scopes: true`.
4. Opera delivers `{ state, ok: true, mode: "authorized", hub, scopes, profile, keyScope? }` (or `mode: "invite"` with a one-time link on older hubs lacking `AuthorizeDevice`) using one of two callback modes:
   - **Localhost callback** (`port` `1024..65535`): Opera sends `POST http://127.0.0.1:<port>/callback`. Local servers should pin `Access-Control-Allow-Origin` to the exact Opera instance origin and return `Access-Control-Allow-Private-Network: true` for Chromium Private Network Access preflights.
   - **Browser popup mode** (`origin`, HTTPS or localhost): Opera calls `window.opener.postMessage({ type: "sampler-authorize", state, ... }, origin)`. Web apps must verify `event.origin` and `event.data.state`.
   `profile.key` scoping and `keyScope`:
   - `sync` or `secrets` granted → `profile.key` is the master profile key, `keyScope: "profile"`.
   - Only `app` granted (with valid `appId`) → `profile.key` is the HKDF-derived `app_key`, `keyScope: "app"`.
   - Neither → `profile.key` is omitted.
5. On refusal, Opera delivers `{ state, ok: false, error: "denied" }` via the active callback mode.

### App icons and anti-spoofing

- **Optional `icon` field**: `PairV2Request`, `PendingPairInfo`, `AdminRequest::AuthorizeDevice`, and `DeviceInfo` accept an optional `icon` string.
- **Strict validation**: only inline `data:image/png;base64,...` or `data:image/webp;base64,...` URIs up to **16 KiB** (`16_384` bytes) decoded, verified by PNG/WebP magic bytes on the hub. SVG and remote URLs are stripped to prevent XSS, IP tracking, and post-approval icon swaps.
- **Frozen presentation**: approved icons are stored in `devices.json` at approval time and rendered inside neutral frames (never Opera's primary brand badge).
- **Anti-spoofing rules**:
  - **Verified web `origin`**: in popup mode, Opera displays the browser-verified `origin` and warns if a non-local `origin` does not match a reverse-DNS `app_id`.
  - **Duplicate `app_id` warning**: Opera warns the user before approval when another already-paired device shares the same `app_id`.
  - **Domain verification (optional / future)**: reverse-DNS `app_id`s can publish `https://<domain>/.well-known/sampler-app.json` declaring their signing key/icon for a verified badge.

## Cryptography

- **Invite code KDF**: Argon2id derives the temporary invite endpoint key and proof key from the human-typed code.
- **Profile key wrapping**: Argon2id (`memory_kib`, `passes`, `salt`) seals the 32-byte profile key; optional WebAuthn PRF wraps it with HKDF-SHA256 + XChaCha20-Poly1305.
- **Record sealing**: Clients seal every synced record payload with XChaCha20-Poly1305 using the profile key. The hub seals stored SQLite rows again at rest with its own `data.key`.
- **Machine tag**: Devices hash their raw OS identifier per hub before sending it:

```text
machine_tag = hex(SHA-256("sampler-hub-machine-1" || hub_endpoint_id_32_bytes || raw_id_utf8))
```

## Test vectors

These vectors are asserted by unit tests in `crates/sampler-hub-proto/src/lib.rs` (and `crates/sampler-hub-client/src/profile.rs` for `app_key`).

### `HubRequest::Hello` frame

- JSON: `{"type":"hello"}` (16 bytes, `0x00000010`)
- Frame (hex): `000000107b2274797065223a2268656c6c6f227d`

### `machine_tag`

- Hub `EndpointId` (32 bytes): `0x11` repeated 32 times
- Raw id: `"device-123"`
- Expected hex: `e7043dbd374828c4f4798b611dba90d864a1ae915940c3ec743b18eb8f1fe995`

### `app_id` and collection validation

- Valid `app_id`: `"com.example.notes"`, `"my-app_1"`
- Invalid `app_id`: `""`, `".hidden"`, `"com..example"`, `"bad/id"`, `"bad id"`
- Valid collections for `com.example.notes`: `"app:com.example.notes"`, `"app:com.example.notes:prefs"`, `"app:com.example.notes:v1:state"`
- Invalid collections for `com.example.notes`: `"app:com.example.notes:"`, `"app:com.other.app"`, `"app:com.example.notes2"`, `"conversations"`

### `app_key` derivation

- `profile_key`: `[0x07; 32]` (32 bytes of `0x07`)
- `app_id`: `"com.example.notes"`
- Expected base64 `app_key`: `ccOLASPG32VtR0PtFVIyDA5s5SbfB94Id+pd9Rbqwt4=`

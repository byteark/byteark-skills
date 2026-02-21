---
name: byteark-signed-url
description: ByteArk Signed URL generation for protecting video and streaming content. Covers the ark-v2 signing algorithm, VOD and HLS live stream protection, path prefix signing, IP/geo restrictions. Language-agnostic with SDK references for JavaScript, PHP, and Go. Use when implementing URL signing, content protection, or access control for ByteArk video delivery.
---

# ByteArk Signed URL

Signed URLs protect video and streaming content by requiring a cryptographic signature in every request. The origin server validates the signature and expiration before serving content, preventing unauthorized access and hotlinking.

**Language-agnostic principle:** The signing algorithm (ByteArk Signature Version 2, `ark-v2`) is fully documented in [references/algorithm.md](references/algorithm.md) with pseudocode. Claude can implement signing in **any** language. The official SDKs (JS, PHP, Go) are convenience wrappers around this same algorithm.

> **⛔ Server-side only:** Signed URLs must be generated on the server. Never sign URLs in frontend/browser code — this would expose the `access_secret`, allowing anyone to generate their own signed URLs and bypass content protection entirely.

## When to Use

- **VOD protection** — sign individual video URLs (MP4, HLS manifest)
- **Live stream protection** — sign with `path_prefix` so all HLS segments under the prefix share one signature
- **IP-restricted access** — bind a signed URL to a specific client IP
- **Geo-restricted access** — allow or block by country code
- **User-agent binding** — bind a signed URL to a specific browser user-agent

## Reference Files

| Topic | File |
|-------|------|
| Signing algorithm, pseudocode, test vector | [references/algorithm.md](references/algorithm.md) |
| JavaScript SDK (`byteark-sdk`) | [references/sdk-javascript.md](references/sdk-javascript.md) |
| PHP SDK (`byteark/byteark-sdk-php`) | [references/sdk-php.md](references/sdk-php.md) |
| Go SDK (`byteark-sdk-go`) | [references/sdk-go.md](references/sdk-go.md) |

Read `algorithm.md` first if implementing in a language without an SDK. Read the relevant SDK file if using JS, PHP, or Go.

## Signer Options

These options are set once when creating a signer instance:

| Option | Type | Required | Description |
|--------|------|----------|-------------|
| `access_id` | string | yes | Access key ID (provided by ByteArk) |
| `access_secret` | string | yes | Secret key for signing (provided by ByteArk) |
| `default_age` | integer | no | Default URL lifetime in seconds (default: `900` = 15 minutes) |

## Sign Parameters

All SDKs use the same 3-argument signature: `sign(url, expires, options)`.

- `expires` — Unix timestamp (int). Pass `null`/`0` to use `current_time + default_age`.
- `options` — per-URL signing options (object/array/map):

| Option | Type | Description |
|--------|------|-------------|
| `method` | string | HTTP method (default: `GET`). Not included in query params. |
| `path_prefix` | string | Path prefix for HLS signing (e.g. `/live/stream01/`). Replaces URL path in signature. |
| `client_ip` | string | Client IP address to bind to. Value is hashed but NOT exposed in URL. |
| `user_agent` | string | User-agent string to bind to. Value is hashed but NOT exposed in URL. |
| `geo_allow` | string | Comma-separated country codes to allow (e.g. `TH,SG`). |
| `geo_block` | string | Comma-separated country codes to block (e.g. `CN,RU`). |

## Output URL Parameters

A signed URL appends these query parameters:

| Parameter | Value | Always present |
|-----------|-------|----------------|
| `x_ark_access_id` | The access key ID | yes |
| `x_ark_auth_type` | `ark-v2` | yes |
| `x_ark_expires` | Unix timestamp | yes |
| `x_ark_signature` | Base64url-encoded MD5 signature | yes |
| `x_ark_path_prefix` | The path prefix value | only if `path_prefix` set |
| `x_ark_client_ip` | `1` (flag only, actual IP is hidden) | only if `client_ip` set |
| `x_ark_user_agent` | `1` (flag only, actual value is hidden) | only if `user_agent` set |
| `x_ark_geo_allow` | Country codes | only if `geo_allow` set |
| `x_ark_geo_block` | Country codes | only if `geo_block` set |

## Quick Examples

### Basic VOD Signing

```
Input URL:  https://example.cdn.byteark.com/videos/intro.mp4
Access ID:  my-access-id
Secret:     my-secret-key
Expires:    1700000000

Output URL: https://example.cdn.byteark.com/videos/intro.mp4
            ?x_ark_access_id=my-access-id
            &x_ark_auth_type=ark-v2
            &x_ark_expires=1700000000
            &x_ark_signature=<base64url-md5>
```

### HLS Live Stream with Path Prefix

```
Input URL:    https://example.cdn.byteark.com/live/stream01/playlist.m3u8
Path Prefix:  /live/stream01/

Output URL: https://example.cdn.byteark.com/live/stream01/playlist.m3u8
            ?x_ark_access_id=my-access-id
            &x_ark_auth_type=ark-v2
            &x_ark_expires=1700000000
            &x_ark_path_prefix=%2Flive%2Fstream01%2F
            &x_ark_signature=<base64url-md5>
```

The `path_prefix` signature covers all segment URLs under `/live/stream01/`, so the player can fetch `.ts` segments without re-signing each one.

## Common Patterns

### VOD — Sign a Single Video URL

Sign the full URL path. No `path_prefix` needed.

```javascript
const url = signer.sign('https://cdn.example.com/videos/movie.mp4', null, {})
```

### VOD HLS — Sign with Path Prefix

For HLS VOD, use `path_prefix` so the manifest and all segments share one signature:

```javascript
const url = signer.sign(
  'https://cdn.example.com/videos/abc123/playlist.m3u8',
  null,
  { path_prefix: '/videos/abc123/' }
)
```

### Live HLS — Sign with Path Prefix

Live streams **require** `path_prefix` because segments are generated dynamically:

```javascript
const url = signer.sign(
  'https://cdn.example.com/live/channel1/playlist.m3u8',
  null,
  { path_prefix: '/live/channel1/' }
)
```

### IP-Restricted Signing

Bind the URL to a specific client IP. The IP is included in the hash but only a `=1` flag appears in the URL:

```javascript
const url = signer.sign(
  'https://cdn.example.com/videos/movie.mp4',
  null,
  { client_ip: '203.0.113.50' }
)
```

### Geo-Restricted Signing

Allow access only from specific countries:

```javascript
const url = signer.sign(
  'https://cdn.example.com/live/stream/playlist.m3u8',
  null,
  { path_prefix: '/live/stream/', geo_allow: 'TH,SG,MY' }
)
```

Block specific countries:

```javascript
const url = signer.sign(
  'https://cdn.example.com/live/stream/playlist.m3u8',
  null,
  { path_prefix: '/live/stream/', geo_block: 'CN,RU' }
)
```

### Combined Restrictions

Multiple restrictions can be combined in a single signed URL:

```javascript
const url = signer.sign(
  'https://cdn.example.com/live/premium/playlist.m3u8',
  null,
  {
    path_prefix: '/live/premium/',
    client_ip: '203.0.113.50',
    geo_allow: 'TH',
  }
)
```

## Verification

The JS and Go SDKs support verifying a signed URL (PHP does not — see [algorithm.md](references/algorithm.md) for manual implementation):

1. Parse query parameters from the URL
2. Check if the URL has expired (compare `x_ark_expires` with current time)
3. If `x_ark_path_prefix` is present, verify the URL path starts with that prefix
4. Recompute the signature using the extracted parameters and the secret key
5. Compare the computed signature with `x_ark_signature`

**Limitation:** SDK verify() cannot validate `client_ip` or `user_agent` restrictions because their actual values are masked (`=1`) in the URL. To verify these, recompute the signature with the original values using the algorithm in [references/algorithm.md](references/algorithm.md).

## Implementation Checklist

When implementing signed URLs:

1. **Generate signed URLs server-side only** — never expose the `access_secret` in frontend/browser code
2. Store `access_id` and `access_secret` in environment variables — never hardcode
3. Set appropriate `default_age` (shorter = more secure, longer = more user-friendly)
4. Use `path_prefix` for all HLS content (both VOD and live)
5. Add `client_ip` restriction for premium content when the client IP is known
6. Add `geo_allow`/`geo_block` for region-restricted content

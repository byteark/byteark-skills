# Signing Algorithm — ByteArk Signature Version 2 (ark-v2)

This document describes the exact signing algorithm so it can be implemented in any programming language.

## Overview

1. Build a **string-to-sign** from the URL and signing options
2. Compute **MD5** hash of the string-to-sign (raw binary)
3. **Base64url-encode** the hash (URL-safe base64 without padding)
4. Append signature and metadata as **query parameters** to the URL

## Option Key Canonicalization

Before processing, all option keys are canonicalized:
- Convert to lowercase
- Replace dashes (`-`) with underscores (`_`)

Example: `Client-IP` becomes `client_ip`

## String-to-Sign Construction

The string-to-sign is built by joining an **array of lines** with newline (`\n`). The array is variable-length — custom policy lines are inserted between the path and the expiration timestamp.

### Base lines (always present)

```
lines = [METHOD, HOST, PATH_OR_PREFIX, ...CUSTOM_POLICY_LINES, EXPIRES, ACCESS_SECRET]
```

| Part | Value |
|------|-------|
| `METHOD` | The HTTP method from options, default `GET` |
| `HOST` | Hostname extracted from the input URL (including port if present) |
| `PATH_OR_PREFIX` | If `path_prefix` is set, use `path_prefix`. Otherwise, use the URL pathname. |
| `CUSTOM_POLICY_LINES` | Zero or more lines inserted here (see below) |
| `EXPIRES` | Unix timestamp as string |
| `ACCESS_SECRET` | The secret key |

**Important:** When there are no custom policy lines, the array has exactly **5 elements** (METHOD, HOST, PATH, EXPIRES, SECRET). There is **no empty line** — the policy lines are simply absent.

### Custom Policy Lines

All sign options **except** `method` and `path_prefix` become custom policy lines. Each line has the format `{key}:{value}`.

Common policy options:

| Option | Policy line format |
|--------|-------------------|
| `client_ip` | `client_ip:{value}` |
| `user_agent` | `user_agent:{value}` |
| `geo_allow` | `geo_allow:{value}` |
| `geo_block` | `geo_block:{value}` |

**Rules:**
- Only include lines for options that are actually set
- Sort lines **alphabetically** by the full `key:value` string
- Concatenate into the array (do NOT join into a single string first)

### Example: No custom policies (5 lines)

URL `http://example.com/video.mp4`, expires `1700000000`, secret `mysecret`:

```
GET\nexample.com\n/video.mp4\n1700000000\nmysecret
```

Visually:

```
GET
example.com
/video.mp4
1700000000
mysecret
```

### Example: With client_ip (6 lines)

Same URL with `client_ip: "1.2.3.4"`:

```
GET
example.com
/video.mp4
client_ip:1.2.3.4
1700000000
mysecret
```

### Example: With path_prefix and client_ip (6 lines)

URL `http://example.com/live/ch1/playlist.m3u8` with `path_prefix: "/live/ch1/"` and `client_ip: "1.2.3.4"`:

```
GET
example.com
/live/ch1/
client_ip:1.2.3.4
1700000000
mysecret
```

Note: `path_prefix` replaces the URL path but is NOT a policy line.

## Hash and Encode

1. Compute `MD5(string_to_sign)` → 16 bytes of raw binary
2. Base64-encode the 16 bytes → standard base64 string
3. Make URL-safe:
   - Replace `+` with `-`
   - Replace `/` with `_`
   - Strip trailing `=` characters

## Query Parameter Construction

Build query parameters from the signing metadata. Parameters are sorted **alphabetically** by key:

| Key | Value | Condition |
|-----|-------|-----------|
| `x_ark_access_id` | The access ID | always |
| `x_ark_auth_type` | `ark-v2` | always |
| `x_ark_client_ip` | `1` | only if `client_ip` set |
| `x_ark_expires` | Unix timestamp string | always |
| `x_ark_geo_allow` | Country codes | only if `geo_allow` set |
| `x_ark_geo_block` | Country codes | only if `geo_block` set |
| `x_ark_path_prefix` | The path prefix value | only if `path_prefix` set |
| `x_ark_signature` | The base64url signature | always |
| `x_ark_user_agent` | `1` | only if `user_agent` set |

**Value masking:** `client_ip` and `user_agent` actual values are included in the hash but the query string only shows `1` as a flag.

**Final URL:** `{original_url}?{sorted_query_params}`

## Pseudocode — sign()

```python
function sign(url, expires, options):
    # Canonicalize option keys
    options = canonicalize_keys(options)  # lowercase, dash→underscore

    # Parse URL
    parsed = parse_url(url)
    host = parsed.host       # includes port if present
    path = parsed.pathname

    # Determine expiration
    if not expires:
        expires = current_unix_time() + signer.default_age  # default 900

    # Build the lines array
    lines = []
    lines.append(options.method or "GET")
    lines.append(host)
    lines.append(options.path_prefix or path)

    # Append custom policy lines (all options except method and path_prefix)
    policy_lines = []
    for key, value in options:
        if key != "method" and key != "path_prefix":
            policy_lines.append(key + ":" + value)
    policy_lines.sort()
    lines.extend(policy_lines)

    lines.append(str(expires))
    lines.append(signer.access_secret)

    # Join and hash
    string_to_sign = "\n".join(lines)
    raw_md5 = md5(string_to_sign)           # 16 bytes binary
    b64 = base64_encode(raw_md5)             # standard base64
    signature = b64.replace("+", "-").replace("/", "_").rstrip("=")

    # Build query params
    params = {
        "x_ark_access_id": signer.access_id,
        "x_ark_auth_type": "ark-v2",
        "x_ark_expires": str(expires),
        "x_ark_signature": signature,
    }

    for key, value in options:
        if key == "method":
            continue  # method is never in query params
        if key in ("client_ip", "user_agent"):
            params["x_ark_" + key] = "1"    # masked value
        else:
            params["x_ark_" + key] = value

    # Sort and encode query string
    query = sorted_urlencode(params)  # alphabetical by key

    return url + "?" + query
```

## Pseudocode — verify()

```python
function verify(signed_url, now=None):
    # Parse the signed URL
    parsed = parse_url(signed_url)
    params = parse_query(parsed.query)

    # Check required params exist
    required = ["x_ark_access_id", "x_ark_auth_type", "x_ark_expires", "x_ark_signature"]
    for key in required:
        if key not in params:
            return false

    # Check expiration
    if not now:
        now = current_unix_time()
    if int(params["x_ark_expires"]) < now:
        return false

    # Check path prefix condition
    if "x_ark_path_prefix" in params:
        if not parsed.pathname.startswith(params["x_ark_path_prefix"]):
            return false

    # Rebuild sign options from query params
    sign_options = {}
    for key, value in params:
        if key starts with "x_ark_" and key not in required_keys:
            sign_options[key.removeprefix("x_ark_")] = value

    # Re-sign the base URL (without query params) and compare
    base_url = parsed.scheme + "://" + parsed.host + parsed.pathname
    expected_url = sign(base_url, int(params["x_ark_expires"]), sign_options)
    expected_params = parse_query(parse_url(expected_url).query)

    return params["x_ark_signature"] == expected_params["x_ark_signature"]
```

**Note on client_ip/user_agent verification:** The SDK verify() functions rebuild options from query params, where `client_ip` and `user_agent` have value `1` (masked). This means SDK verify() works for basic, path_prefix, and geo-restricted URLs, but **cannot** verify `client_ip` or `user_agent` restrictions because the original values are not in the URL. To verify IP/UA-restricted URLs, you must recompute the signature with the original values.

## Test Vectors

Use these to validate any implementation. All use the same credentials:

```
Access ID:     2Aj6Wkge4hi1ZYLp0DBG
Access Secret: 31sX5C0lcBiWuGPTzRszYvjxzzI3aCZjJi85ZyB7
Base URL:      http://inox.qoder.byteark.com/video-objects/QDuxJm02TYqJ/playlist.m3u8
Expires:       1514764800
```

### Basic (no options)

String-to-sign (5 lines):

```
GET
inox.qoder.byteark.com
/video-objects/QDuxJm02TYqJ/playlist.m3u8
1514764800
31sX5C0lcBiWuGPTzRszYvjxzzI3aCZjJi85ZyB7
```

Expected signature: `cLwtn96a-YPY7jt8ZKSf_Q`

Expected URL:

```
http://inox.qoder.byteark.com/video-objects/QDuxJm02TYqJ/playlist.m3u8
  ?x_ark_access_id=2Aj6Wkge4hi1ZYLp0DBG
  &x_ark_auth_type=ark-v2
  &x_ark_expires=1514764800
  &x_ark_signature=cLwtn96a-YPY7jt8ZKSf_Q
```

### With path_prefix

Options: `path_prefix: "/video-objects/QDuxJm02TYqJ/"`

String-to-sign (5 lines — path_prefix replaces path, not a policy line):

```
GET
inox.qoder.byteark.com
/video-objects/QDuxJm02TYqJ/
1514764800
31sX5C0lcBiWuGPTzRszYvjxzzI3aCZjJi85ZyB7
```

Expected signature: `334wInm0jKfC6LCm23zndA`

### With client_ip

Options: `client_ip: "103.253.132.65"`

String-to-sign (6 lines):

```
GET
inox.qoder.byteark.com
/video-objects/QDuxJm02TYqJ/playlist.m3u8
client_ip:103.253.132.65
1514764800
31sX5C0lcBiWuGPTzRszYvjxzzI3aCZjJi85ZyB7
```

Expected signature: `Gr9T_ZdHDy8l8CCPxpFjNg`

### With client_ip + user_agent

Options: `client_ip: "103.253.132.65"`, `user_agent: "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_4) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.68 Safari/537.36"`

String-to-sign (7 lines):

```
GET
inox.qoder.byteark.com
/video-objects/QDuxJm02TYqJ/playlist.m3u8
client_ip:103.253.132.65
user_agent:Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_4) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.68 Safari/537.36
1514764800
31sX5C0lcBiWuGPTzRszYvjxzzI3aCZjJi85ZyB7
```

Expected signature: `yYFkwZolbxCarOLHuKjD7w`

### With HTTP method HEAD

Options: `method: "HEAD"`

String-to-sign (5 lines):

```
HEAD
inox.qoder.byteark.com
/video-objects/QDuxJm02TYqJ/playlist.m3u8
1514764800
31sX5C0lcBiWuGPTzRszYvjxzzI3aCZjJi85ZyB7
```

Expected signature: `QULE8DQ08f8fhFC-1gDUWQ`

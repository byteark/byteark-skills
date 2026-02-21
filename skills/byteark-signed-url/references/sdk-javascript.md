# JavaScript SDK — byteark-sdk

> **⛔ Server-side only (Node.js).** This SDK must be used in server-side JavaScript (Node.js, Deno, Bun). Never use it in frontend/browser code — the `access_secret` would be exposed to users.

## Install

```bash
npm install byteark-sdk
```

## Import

```javascript
// ES6
import { ByteArkV2UrlSigner } from 'byteark-sdk'

// CommonJS
const { ByteArkV2UrlSigner } = require('byteark-sdk')
```

## Create Signer

```javascript
const signer = new ByteArkV2UrlSigner({
  access_id: 'your-access-id',
  access_secret: 'your-access-secret',
  default_age: 900, // optional, seconds (default: 900)
})
```

## sign(url, expires?, options?)

Returns a signed URL string.

**Parameters:**
- `url` (string) — the URL to sign
- `expires` (number | null) — Unix timestamp; if `null`, uses `current_time + default_age`
- `options` (object) — signing options

### Basic Signing

```javascript
const signedUrl = signer.sign(
  'https://cdn.example.com/videos/movie.mp4'
)
```

### With Custom Expiration

```javascript
const signedUrl = signer.sign(
  'https://cdn.example.com/videos/movie.mp4',
  1700000000
)
```

### With Path Prefix (HLS)

```javascript
const signedUrl = signer.sign(
  'https://cdn.example.com/live/stream01/playlist.m3u8',
  null,
  { path_prefix: '/live/stream01/' }
)
```

### With Client IP Restriction

```javascript
const signedUrl = signer.sign(
  'https://cdn.example.com/videos/movie.mp4',
  null,
  { client_ip: '203.0.113.50' }
)
```

### With Geo Restriction

```javascript
const signedUrl = signer.sign(
  'https://cdn.example.com/live/stream/playlist.m3u8',
  null,
  {
    path_prefix: '/live/stream/',
    geo_allow: 'TH,SG',
  }
)
```

### With User-Agent Binding

```javascript
const signedUrl = signer.sign(
  'https://cdn.example.com/videos/movie.mp4',
  null,
  { user_agent: req.headers['user-agent'] }
)
```

### Skip URL Encoding

By default the SDK URL-encodes the query string. Set `skip_url_encoding` on the **signer** (not per-sign):

```javascript
const signer = new ByteArkV2UrlSigner({
  access_id: 'your-access-id',
  access_secret: 'your-access-secret',
  skip_url_encoding: true,
})
```

## verify(url, now?)

Returns `true` if the URL signature is valid and not expired. Throws on failure:
- `ByteArkSignedUrlExpiredError` — URL has expired
- `ByteArkSignedUrlInvalidConditionError` — path prefix mismatch
- `ByteArkSignedUrlInvalidSignatureError` — signature mismatch

```javascript
const isValid = signer.verify(
  'https://cdn.example.com/videos/movie.mp4?x_ark_access_id=...&x_ark_signature=...',
  1700000000  // optional: override "now" timestamp for testing
)
```

**Note:** verify() rebuilds sign options from query params. Since `client_ip` and `user_agent` values are masked in the URL (`=1`), verify() cannot validate IP/UA-restricted URLs. It works for basic, path_prefix, and geo-restricted URLs.

## Express.js Example

```javascript
import express from 'express'
import { ByteArkV2UrlSigner } from 'byteark-sdk'

const app = express()

const signer = new ByteArkV2UrlSigner({
  access_id: process.env.BYTEARK_ACCESS_ID,
  access_secret: process.env.BYTEARK_ACCESS_SECRET,
  default_age: 3600,
})

app.get('/api/video/:id/url', (req, res) => {
  const videoUrl = `https://cdn.example.com/videos/${req.params.id}/playlist.m3u8`
  const signedUrl = signer.sign(videoUrl, null, {
    path_prefix: `/videos/${req.params.id}/`,
    client_ip: req.ip,
  })
  res.json({ url: signedUrl })
})
```

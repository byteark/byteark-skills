# Form Upload SDK (Frontend)

Pre-built upload modal that handles file selection, upload progress, and video processing. Fastest way to add video uploading to a web application.

> **Environment: Frontend only.** This SDK runs in the browser and opens a modal overlay.

## Prerequisites

1. Create an Uploader Form in ByteArk Stream: **Manage > Plug-in > Uploader Forms**
2. Configure form name, ownership, and allowed domains
3. Get `formId` (Key) and `formSecret` from the credentials tab

## Setup

```html
<script src="https://byteark-sdk.cdn.byteark.com/stream/upload-sdk/v1/stream-upload-sdk.min.js"></script>
<script>
  stream.config.formId = '{YOUR_FORM_ID}';
  stream.config.token = '{YOUR_FORM_ACCESS_TOKEN}'; // JWT, not the raw formSecret
</script>
```

## Token Generation

The `token` is a JWT signed with your `formSecret` using HS256 algorithm. **Generate this on your backend** — do not expose `formSecret` in frontend code for the Form Upload SDK.

**JWT Payload:**

```json
{
  "exp": 1700000000
}
```

- `exp` — expiration as Unix timestamp (e.g., current time + 604800 for 7-day validity)

**Example (Node.js backend generating token for frontend):**

```typescript
import jwt from 'jsonwebtoken';

const FORM_SECRET = process.env.BYTEARK_FORM_SECRET;

function generateFormToken(): string {
  return jwt.sign(
    { exp: Math.floor(Date.now() / 1000) + 604800 }, // 7 days
    FORM_SECRET,
    { algorithm: 'HS256' }
  );
}

// Pass the generated token to your frontend
```

## API

### `stream.uploadVideo(callback, [options])`

Opens the upload modal and handles the entire upload flow.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `callback` | `function(video)` | Called with the upload result when complete |
| `options` | `object` | Optional configuration |

**Options:**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `multiple` | `boolean` | `false` | Allow multiple file uploads |
| `skipEditing` | `boolean` | `false` | Skip the video editing/metadata step |

**Callback `video` object:**

The callback receives a video object. Access the playback URL via:
- `video.object.adaptive_bitrate_video_url` — HLS adaptive bitrate URL

## Full Example

```html
<!DOCTYPE html>
<html>
<head>
  <title>Video Upload</title>
</head>
<body>
  <button id="uploadBtn">Upload Video</button>
  <input type="hidden" id="video_url">

  <script src="https://byteark-sdk.cdn.byteark.com/stream/upload-sdk/v1/stream-upload-sdk.min.js"></script>
  <script>
    stream.config.formId = 'your-form-id';
    stream.config.token = 'jwt-token-from-backend';

    document.getElementById('uploadBtn').addEventListener('click', function() {
      stream.uploadVideo(function(video) {
        var url = video.object.adaptive_bitrate_video_url;
        document.getElementById('video_url').value = url;
        console.log('Playback URL:', url);
      }, {
        multiple: false,
        skipEditing: true
      });
    });
  </script>
</body>
</html>
```

## Modal Sections

The upload modal provides four sections:

1. **Video file management** — drag & drop or browse for files
2. **Project selection** — choose destination project
3. **Processing results** — upload progress and status
4. **Geo-blocking** — configure geographic restrictions

## Security

- **Domain whitelist**: Configure allowed domains in form settings to prevent unauthorized use of the form
- **JWT expiration**: Set appropriate `exp` values — shorter is more secure
- **Secret rotation**: Reset the form secret in ByteArk Stream if compromised
- **Token generation**: Always generate the JWT on the backend; only pass the signed token to frontend

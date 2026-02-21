# Webhooks (Backend)

Receive real-time HTTP POST notifications when video status changes in ByteArk Stream.

> **Environment: Backend only.** You must expose an HTTP endpoint to receive webhook calls from ByteArk Stream.

## Setup

1. Prepare an HTTP endpoint that accepts POST requests with JSON body
2. In ByteArk Stream: **Manage Project > Webhooks > New Webhook**
3. Configure:
   - **Name** — webhook identifier
   - **URL** — your HTTP endpoint URL
   - **Secret Key** — shared secret sent in `X-Byteark-Hooks` header for verification

## Event Types

| Event Name | Description |
|------------|-------------|
| `byteark.stream.video.sourceWaiting` | Video created, awaiting file upload |
| `byteark.stream.video.sourceIngression` | File uploaded, validation in progress |
| `byteark.stream.video.processing` | Video entered processing/encoding queue |
| `byteark.stream.video.partiallyCompleted` | At least one resolution ready, preview available |
| `byteark.stream.video.completed` | All resolutions processed, ready for playback |
| `byteark.stream.video.updated` | Video metadata changed (via web interface or API) |
| `byteark.stream.video.deleted` | Video deleted |
| `byteark.stream.video.failed` | Video processing failed |

## Video Lifecycle

```
sourceWaiting -> sourceIngression -> processing -> partiallyCompleted -> completed
                                                                           |
                                                                      Ready to play
```

Additional events:
- `updated` — can fire at any time when metadata changes
- `deleted` — fires when a video is removed
- `failed` — fires if processing encounters an error

## Payload Format

Webhooks deliver JSON POST requests with the following structure:

```json
{
  "eventName": "byteark.stream.video.completed",
  "payload": {
    "videoKey": "abc123",
    "videoTitle": "My Video.mp4",
    "createdAt": "2024-01-15T10:30:00Z",
    "video": {
      "id": 12345,
      "key": "abc123",
      "title": "My Video",
      "coverImage": {
        "large": "https://...",
        "medium": "https://...",
        "small": "https://..."
      },
      "primaryPlaybackUrl": {
        "hls": "https://your-playback-domain/streams/abc123/playlist.m3u8"
      }
    }
  }
}
```

### Payload Fields

| Field | Type | Description |
|-------|------|-------------|
| `eventName` | `string` | Event type identifier (e.g., `byteark.stream.video.completed`) |
| `payload.videoKey` | `string` | Unique video identifier |
| `payload.videoTitle` | `string` | Video title / original filename |
| `payload.createdAt` | `string` | Video creation timestamp (ISO 8601) |
| `payload.video` | `object` | Complete video object with metadata, processing state, output formats, playback URLs, custom fields, and geoblocking policies |

## Security

ByteArk Stream sends the configured secret key in the `X-Byteark-Hooks` HTTP header. **Always verify this header** before processing the webhook.

```typescript
function verifyWebhook(req: Request): boolean {
  const secret = req.headers['x-byteark-hooks'];
  return secret === process.env.BYTEARK_WEBHOOK_SECRET;
}
```

## Express.js Example

```typescript
import express from 'express';

const app = express();
app.use(express.json());

const WEBHOOK_SECRET = process.env.BYTEARK_WEBHOOK_SECRET!;

app.post('/webhooks/byteark', (req, res) => {
  // Verify webhook authenticity
  const secret = req.headers['x-byteark-hooks'];
  if (secret !== WEBHOOK_SECRET) {
    return res.status(401).json({ error: 'Unauthorized' });
  }

  const { eventName, payload } = req.body;

  switch (eventName) {
    case 'byteark.stream.video.sourceWaiting':
      // Video object created, waiting for file upload
      console.log(`Video ${payload.videoKey} awaiting upload`);
      break;

    case 'byteark.stream.video.sourceIngression':
      // File uploaded, being validated
      console.log(`Video ${payload.videoKey} file received`);
      break;

    case 'byteark.stream.video.processing':
      // Encoding in progress
      console.log(`Video ${payload.videoKey} processing`);
      break;

    case 'byteark.stream.video.partiallyCompleted':
      // Preview available (at least one resolution ready)
      console.log(`Video ${payload.videoKey} preview ready`);
      break;

    case 'byteark.stream.video.completed':
      // All resolutions ready — video is fully playable
      console.log(`Video ${payload.videoKey} is ready`);
      // Update your database with playback URL
      // payload.video.primaryPlaybackUrl contains the HLS URL
      break;

    case 'byteark.stream.video.updated':
      // Metadata changed
      console.log(`Video ${payload.videoKey} metadata updated`);
      break;

    case 'byteark.stream.video.deleted':
      // Video removed — clean up references in your system
      console.log(`Video ${payload.videoKey} deleted`);
      break;

    case 'byteark.stream.video.failed':
      // Processing failed — handle error
      console.error(`Video ${payload.videoKey} processing failed`);
      break;

    default:
      console.log(`Unhandled event: ${eventName}`);
  }

  // Always respond 200 to acknowledge receipt
  res.status(200).json({ received: true });
});
```

## Next.js API Route Example

```typescript
// app/api/webhooks/byteark/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function POST(req: NextRequest) {
  const secret = req.headers.get('x-byteark-hooks');
  if (secret !== process.env.BYTEARK_WEBHOOK_SECRET) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }

  const { eventName, payload } = await req.json();

  if (eventName === 'byteark.stream.video.completed') {
    // Video is ready — update your database
    await db.video.update({
      where: { bytearkKey: payload.videoKey },
      data: {
        status: 'ready',
        playbackUrl: payload.video.primaryPlaybackUrl?.hls,
      },
    });
  }

  if (eventName === 'byteark.stream.video.failed') {
    await db.video.update({
      where: { bytearkKey: payload.videoKey },
      data: { status: 'failed' },
    });
  }

  return NextResponse.json({ received: true });
}
```

## Testing

- Use the **Test Webhook** feature in ByteArk Stream project settings to send a test payload to your endpoint
- Monitor delivery status in the **Event Logs** section of the webhook settings
- During development, use tools like ngrok to expose your local endpoint

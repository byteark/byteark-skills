---
name: byteark-stream
description: ByteArk Stream video management integration. Covers video uploading (Form Upload SDK, Video Upload SDK, REST API), video retrieval and listing via REST API, and webhook-based status updates. Includes frontend/backend classification for each integration method. Use when building video CMS features, uploading videos, querying video metadata, or handling video processing events with ByteArk Stream.
---

# ByteArk Stream

Video management platform for uploading, processing, and delivering video content. Provides multiple upload methods, REST APIs for video management, and webhooks for real-time processing status updates.

**Frontend/Backend classification:** Each integration method is classified by where it runs. Using the wrong one in the wrong context will either expose secrets or fail to work.

## Integration Methods

| Method | Environment | Use Case | Auth |
|--------|-------------|----------|------|
| Form Upload SDK | **Frontend** | Drop-in upload modal/overlay — fastest to integrate | Form ID + JWT token |
| Video Upload SDK | **Frontend** | Programmatic upload with progress tracking, pause/resume | Form ID + Form Secret |
| REST API Upload | **Backend** | Server-to-server upload, automated pipelines | Personal Access Token |
| REST API Get/List | **Backend** | Query video metadata, build video listings | Personal Access Token |
| Webhooks | **Backend** | Receive video processing status updates | Secret Key (header verification) |

## Reference Files

| Topic | File |
|-------|------|
| Form Upload SDK (frontend modal) | [references/form-upload-sdk.md](references/form-upload-sdk.md) |
| Video Upload SDK (frontend programmatic) | [references/video-upload-sdk.md](references/video-upload-sdk.md) |
| REST API (backend video management) | [references/rest-api.md](references/rest-api.md) |
| Webhooks (backend status updates) | [references/webhooks.md](references/webhooks.md) |

Read the relevant reference file for detailed API, options, and code examples.

## Authentication

ByteArk Stream uses two separate auth mechanisms depending on the integration method:

### Personal Access Token (Backend APIs)

Used for all REST API calls. Generate in ByteArk Stream: **Profile > Personal Access Token > Create**.

```
Authorization: Bearer <personal_access_token>
```

Store in environment variables. Never expose in frontend code.

### Form Credentials (Frontend SDKs)

Used by Form Upload SDK and Video Upload SDK. Create in ByteArk Stream: **Manage > Plug-in > Uploader Forms**.

Provides:
- `formId` — form identifier (called "Key" in the credentials tab)
- `formSecret` — form secret for signing/authentication

These are form-level credentials scoped to upload only. Safe for frontend use.

> **Note:** The Form Upload SDK uses a JWT token generated from the `formSecret` (generate the JWT server-side, pass to frontend). The Video Upload SDK uses `formSecret` directly in frontend code — this is acceptable because it is scoped to form-level upload permissions only.

## Quick Start: Choose Your Upload Method

### Need the fastest integration? -> Form Upload SDK (Frontend)

Opens a pre-built modal overlay. No custom UI needed.

```html
<script src="https://byteark-sdk.cdn.byteark.com/stream/upload-sdk/v1/stream-upload-sdk.min.js"></script>
<script>
  stream.config.formId = '{YOUR_FORM_ID}';
  stream.config.token = '{YOUR_FORM_ACCESS_TOKEN}'; // JWT generated server-side

  stream.uploadVideo(function(video) {
    console.log(video.object.adaptive_bitrate_video_url);
  }, { multiple: false });
</script>
```

See [references/form-upload-sdk.md](references/form-upload-sdk.md) for token generation and full options.

### Need custom UI with progress? -> Video Upload SDK (Frontend)

Programmatic control over the upload process with pause/resume support.

```bash
npm install @byteark/video-upload-sdk
```

```typescript
import { VideoUploadManager } from '@byteark/video-upload-sdk';

const uploadManager = new VideoUploadManager({
  serviceName: 'byteark.stream',
  formId: '<formId>',
  formSecret: '<formSecret>',
  projectKey: '<projectKey>',
  onUploadProgress: (job, progress) => {
    console.log(`${progress.percent}%`);
  },
  onUploadCompleted: (job) => {
    console.log('Upload complete');
  },
  onVideosCreated: (videoKeys) => {
    console.log('Videos created:', videoKeys);
  },
});

// Add files from an <input type="file"> element
await uploadManager.addUploadJobs(fileInput.files);
await uploadManager.start();
```

See [references/video-upload-sdk.md](references/video-upload-sdk.md) for full API, pause/resume, and all callbacks.

### Need server-to-server upload? -> REST API (Backend)

Two-step process: create video object, then upload file.

```bash
# Step 1: Create video
curl -X POST https://stream.byteark.com/api/v1/videos \
  -H "Authorization: Bearer $BYTEARK_STREAM_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "projectKey": "your-project-key",
    "videos": [{ "title": "My Video" }]
  }'

# Step 2: Upload file to returned videoKey
curl -X POST https://stream.byteark.com/api/upload/v1/form-data/videos/{videoKey} \
  -H "Authorization: Bearer $BYTEARK_STREAM_API_TOKEN" \
  -F "file=@video.mp4"
```

See [references/rest-api.md](references/rest-api.md) for get/list endpoints and full response schemas.

## Video Lifecycle

Understanding the video processing pipeline:

```
Upload -> Source Waiting -> Source Ingression -> Processing -> Partially Completed -> Completed
                                                                                        |
                                                                                   Ready to play
```

Monitor status via:
- **Polling**: GET `/api/v1/videos/{videoKey}` (see [references/rest-api.md](references/rest-api.md))
- **Webhooks**: Receive POST notifications for each state change (see [references/webhooks.md](references/webhooks.md))

## Webhook Events

| Event | Description |
|-------|-------------|
| `byteark.stream.video.sourceWaiting` | Video created, awaiting file upload |
| `byteark.stream.video.sourceIngression` | File uploaded, validation in progress |
| `byteark.stream.video.processing` | Video entered processing/encoding queue |
| `byteark.stream.video.partiallyCompleted` | At least one resolution ready, preview available |
| `byteark.stream.video.completed` | All resolutions processed, ready for playback |
| `byteark.stream.video.updated` | Video metadata changed |
| `byteark.stream.video.deleted` | Video deleted |
| `byteark.stream.video.failed` | Video processing failed |

See [references/webhooks.md](references/webhooks.md) for payload format and endpoint setup.

## Common Patterns

### Upload + Wait for Processing (Backend)

```typescript
// 1. Create video via REST API (POST /api/v1/videos)
// 2. Upload file via REST API (POST /api/upload/v1/form-data/videos/{videoKey})
// 3. Set up webhook endpoint to receive byteark.stream.video.completed
// 4. When webhook fires, video is ready — use primaryPlaybackUrl for playback
```

### Frontend Upload + Backend Webhook

```
Browser                    Your Backend              ByteArk Stream
  |                            |                          |
  |--- Upload via SDK ---------)------------------------->|
  |                            |                          |
  |                            |<-- Webhook: completed ---|
  |                            |                          |
  |<-- Notify user ------------|                          |
```

### Build a Video Listing Page

```typescript
// Backend: Fetch videos from REST API
const response = await fetch(
  'https://stream.byteark.com/api/v1/videos?projectKey=my-project&includes=tags',
  { headers: { 'Authorization': `Bearer ${process.env.BYTEARK_STREAM_API_TOKEN}` } }
);
const { data, total } = await response.json();

// Frontend: Display videos with cover images and playback URLs
data.forEach(video => {
  // video.title, video.coverImage, video.primaryPlaybackUrl
});
```

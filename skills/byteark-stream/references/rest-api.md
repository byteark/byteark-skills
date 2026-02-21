# REST API (Backend)

Server-side API for video management — create, upload, retrieve, and list videos.

> **Environment: Backend only.** All requests require a Personal Access Token. Never expose this token in frontend code.

## Authentication

All API requests require the `Authorization` header:

```
Authorization: Bearer <personal_access_token>
```

Generate a token in ByteArk Stream: **Profile > Personal Access Token > Create**.

Store in environment variables:

```bash
BYTEARK_STREAM_API_TOKEN=your_personal_access_token
```

## Base URL

```
https://stream.byteark.com
```

---

## Upload Video (2-Step Process)

### Step 1: Create Video Object

**`POST /api/v1/videos`**

Creates one or more video objects and returns video keys for uploading.

**Request Body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `projectKey` | `string` | yes | Target project key |
| `videos` | `object[]` | yes | Array of video objects to create |
| `videos[].title` | `string` | yes | Video title |
| `videos[].tags` | `string[]` | no | Video tags |
| `presetId` | `string` | no | Encoding preset ID (uses project default if omitted) |

**Example Request:**

```bash
curl -X POST https://stream.byteark.com/api/v1/videos \
  -H "Authorization: Bearer $BYTEARK_STREAM_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "projectKey": "your-project-key",
    "videos": [
      {
        "title": "My Video",
        "tags": ["tutorial", "demo"]
      }
    ]
  }'
```

**Example Response:**

The response includes created video objects with:

| Field | Type | Description |
|-------|------|-------------|
| `key` | `string` | Unique video identifier (use for upload and retrieval) |
| `title` | `string` | Video title |
| `primaryPlaybackUrl` | `object` | HLS playback URL (available after processing completes) |

The `primaryPlaybackUrl` contains an HLS manifest URL in the format:
```
https://your-playback-domain/streams/{videoKey}/playlist.m3u8
```

### Step 2: Upload Video File

**`POST /api/upload/v1/form-data/videos/{videoKey}`**

Uploads the actual video file to a created video object.

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `videoKey` | `string` | Video key returned from Step 1 |

**Request:** `multipart/form-data`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `file` | `binary` | yes | Video file |

**Example Request:**

```bash
curl -X POST "https://stream.byteark.com/api/upload/v1/form-data/videos/${VIDEO_KEY}" \
  -H "Authorization: Bearer $BYTEARK_STREAM_API_TOKEN" \
  -F "file=@/path/to/video.mp4"
```

### Step 3: Monitor Processing

After upload, the video enters the processing pipeline. Monitor via:
- **Polling**: `GET /api/v1/videos/{videoKey}` (see below)
- **Webhooks**: Receive `byteark.stream.video.completed` event (see [webhooks.md](webhooks.md))

---

## Get Video

**`GET /api/v1/videos/{videoKey}`**

Retrieve metadata for a single video.

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `videoKey` | `string` | Unique video identifier |

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `includes` | `string[]` | Additional fields to include: `project`, `player`, `tags`, `creator`, `vod.source` |

**Example Request:**

```bash
curl "https://stream.byteark.com/api/v1/videos/${VIDEO_KEY}?includes=tags,project" \
  -H "Authorization: Bearer $BYTEARK_STREAM_API_TOKEN"
```

**Response Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | `number` | Unique numeric ID |
| `key` | `string` | Video key |
| `title` | `string` | Video title |
| `subtitle` | `string` | Video description/subtitle |
| `coverImage` | `object` | Thumbnail URLs with `large`, `medium`, `small` variants |
| `primaryPlaybackUrl` | `object` | Playback info with HLS manifest URL |

---

## List Videos

**`GET /api/v1/videos`**

Retrieve a paginated list of videos.

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `projectKey` | `string` | Filter by project key |
| `tagIds` | `string[]` | Filter by tag IDs (videos with at least one matching tag) |
| `includes` | `string[]` | Additional fields: `project`, `player`, `tags`, `creator`, `vod.source` |
| `size` | `number` | Number of videos per page |

**Example Request:**

```bash
curl "https://stream.byteark.com/api/v1/videos?projectKey=my-project&size=20&includes=tags" \
  -H "Authorization: Bearer $BYTEARK_STREAM_API_TOKEN"
```

**Response:**

```json
{
  "total": 150,
  "from": 1,
  "to": 20,
  "data": [
    {
      "id": 123,
      "key": "abc123",
      "title": "My Video",
      "coverImage": {
        "large": "https://stream.byteark.com/...",
        "medium": "https://stream.byteark.com/...",
        "small": "https://stream.byteark.com/..."
      },
      "primaryPlaybackUrl": {
        "hls": "https://your-playback-domain/streams/abc123/playlist.m3u8"
      }
    }
  ]
}
```

**Pagination fields:**

| Field | Type | Description |
|-------|------|-------------|
| `total` | `number` | Total video count |
| `from` | `number` | Starting position (1-based) |
| `to` | `number` | Ending position |
| `data` | `array` | Array of video objects |

---

## Code Examples

### Node.js: Full Upload Flow

```typescript
const BYTEARK_API_URL = 'https://stream.byteark.com';
const API_TOKEN = process.env.BYTEARK_STREAM_API_TOKEN!;

async function uploadVideo(projectKey: string, title: string, filePath: string) {
  // Step 1: Create video object
  const createResponse = await fetch(`${BYTEARK_API_URL}/api/v1/videos`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${API_TOKEN}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      projectKey,
      videos: [{ title }],
    }),
  });
  const createResult = await createResponse.json();
  const videoKey = createResult.data[0].key;

  // Step 2: Upload file
  const fileBuffer = await fs.promises.readFile(filePath);
  const formData = new FormData();
  formData.append('file', new Blob([fileBuffer]), path.basename(filePath));

  await fetch(`${BYTEARK_API_URL}/api/upload/v1/form-data/videos/${videoKey}`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${API_TOKEN}`,
    },
    body: formData,
  });

  return videoKey; // Use this to track the video
}
```

### Node.js: Get and List Videos

```typescript
const BYTEARK_API_URL = 'https://stream.byteark.com';
const API_TOKEN = process.env.BYTEARK_STREAM_API_TOKEN!;

const headers = { 'Authorization': `Bearer ${API_TOKEN}` };

async function getVideo(videoKey: string) {
  const response = await fetch(
    `${BYTEARK_API_URL}/api/v1/videos/${videoKey}?includes=tags`,
    { headers }
  );
  return response.json();
}

async function listVideos(projectKey: string, size = 20) {
  const params = new URLSearchParams({
    projectKey,
    size: String(size),
    includes: 'tags',
  });
  const response = await fetch(
    `${BYTEARK_API_URL}/api/v1/videos?${params}`,
    { headers }
  );
  return response.json();
}
```

### Express.js: Upload API Endpoint

```typescript
import express from 'express';
import multer from 'multer';

const upload = multer({ storage: multer.memoryStorage() });
const app = express();

const BYTEARK_API_URL = 'https://stream.byteark.com';
const API_TOKEN = process.env.BYTEARK_STREAM_API_TOKEN!;
const PROJECT_KEY = process.env.BYTEARK_PROJECT_KEY!;

app.post('/api/upload', upload.single('video'), async (req, res) => {
  if (!req.file) {
    return res.status(400).json({ error: 'No file provided' });
  }

  // Step 1: Create video on ByteArk Stream
  const createResponse = await fetch(`${BYTEARK_API_URL}/api/v1/videos`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${API_TOKEN}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      projectKey: PROJECT_KEY,
      videos: [{ title: req.body.title || req.file.originalname }],
    }),
  });
  const createResult = await createResponse.json();
  const videoKey = createResult.data[0].key;

  // Step 2: Upload file to ByteArk Stream
  const formData = new FormData();
  formData.append('file', new Blob([req.file.buffer]), req.file.originalname);

  await fetch(`${BYTEARK_API_URL}/api/upload/v1/form-data/videos/${videoKey}`, {
    method: 'POST',
    headers: { 'Authorization': `Bearer ${API_TOKEN}` },
    body: formData,
  });

  // Return the video key for tracking
  res.json({ videoKey, message: 'Upload started. Video will be processed.' });
});
```

# Video Upload SDK (Frontend)

JavaScript SDK for programmatic video uploads with full control over the upload lifecycle — progress tracking, pause, resume, cancel, and batch uploads.

> **Environment: Frontend.** Uses browser `File` / `FileList` APIs. The `formSecret` is a form-level credential scoped to upload only — safe for frontend use.

**Package:** `@byteark/video-upload-sdk`
**Repository:** https://github.com/byteark/video-upload-sdk-js

## Installation

```bash
npm install @byteark/video-upload-sdk
# or
yarn add @byteark/video-upload-sdk
```

## Prerequisites

Create an Uploader Form in ByteArk Stream: **Manage > Plug-in > Uploader Forms**

Required credentials:
- `formId` — form identifier (Key)
- `formSecret` — form secret
- `projectKey` — target project key

## Setup

```typescript
import { VideoUploadManager } from '@byteark/video-upload-sdk';

const uploadManager = new VideoUploadManager({
  serviceName: 'byteark.stream',
  formId: '<formId>',
  formSecret: '<formSecret>',
  projectKey: '<projectKey>',
  onUploadProgress: (job, progress) => {},
  onUploadCompleted: (job) => {},
  onUploadFailed: (job, error) => {},
  onVideosCreated: (videoKeys) => {},
});
```

## Configuration Options

### Required

| Option | Type | Description |
|--------|------|-------------|
| `serviceName` | `string` | Must be `'byteark.stream'` |
| `formId` | `string` | Form identifier |
| `formSecret` | `string` | Form secret |
| `projectKey` | `string` | Target project key in ByteArk Stream |

### Optional

| Option | Type | Description |
|--------|------|-------------|
| `serviceEndpoint` | `string` | Custom endpoint URL (default: `https://stream.byteark.com`) |
| `maximumConcurrentJobs` | `number` | Max simultaneous uploads |
| `overlayPresetId` | `string` | Apply overlay preset to uploaded videos |

### Callbacks

| Callback | Parameters | Fires When |
|----------|------------|------------|
| `onVideosCreated` | `(videoKeys: string[])` | Video objects are created on ByteArk Stream |
| `onUploadStarted` | `(job: UploadJob)` | A job begins uploading |
| `onUploadProgress` | `(job: UploadJob, progress: UploadProgress)` | Upload progress updates (continuous) |
| `onUploadCompleted` | `(job: UploadJob)` | All uploads finish successfully |
| `onUploadFailed` | `(job: UploadJob, error: Error)` | An upload fails |

## Methods

### Upload Control

| Method | Returns | Description |
|--------|---------|-------------|
| `addUploadJobs(files)` | `Promise<void>` | Add files to queue. Accepts `FileList`, `File[]`, or `VideoFileObject[]` |
| `start()` | `Promise<void>` | Start uploading all queued files |
| `pauseUploadById(uploadId)` | `Promise<UploadJob>` | Pause a specific upload |
| `resumeUploadById(uploadId)` | `Promise<UploadJob>` | Resume a paused upload |
| `cancelUploadById(uploadId)` | `Promise<UploadJob>` | Cancel a specific upload (cannot be resumed) |
| `cancelAll()` | `Promise<void>` | Cancel all uploads |
| `setOptions(newOptions)` | `void` | Update config (must call before `start()`) |

### Getters

| Method | Returns | Description |
|--------|---------|-------------|
| `getJobQueue()` | `UploadJob[]` | Get all jobs in queue |
| `getJobByUploadId(id)` | `UploadJob` | Get specific job by upload ID |
| `getIsUploadStarted()` | `boolean` | Check if uploading has started |
| `getIsAllUploadCancelled()` | `boolean` | Check if all uploads are cancelled |

## Types

### VideoFileObject

```typescript
interface VideoFileObject {
  file: File;
  videoMetadata?: {
    title?: string;
    tags?: string;
    [key: string]: unknown;
  };
  useOverlayPreset?: boolean;
}
```

### UploadJob

```typescript
interface UploadJob {
  uploadId: string;
  file: File;
  name: string;
  status: UploadJobStatus;
  progress: UploadProgress;
}
```

### UploadJobStatus

```typescript
type UploadJobStatus = 'pending' | 'uploading' | 'completed' | 'failed' | 'cancelled' | 'paused';
```

### UploadProgress

```typescript
interface UploadProgress {
  bytesUploaded: number;
  bytesTotal: number;
  percent: number; // 0-100
}
```

## Usage Examples

### Basic Upload from File Input

```typescript
import { VideoUploadManager } from '@byteark/video-upload-sdk';

const uploadManager = new VideoUploadManager({
  serviceName: 'byteark.stream',
  formId: 'your-form-id',
  formSecret: 'your-form-secret',
  projectKey: 'your-project-key',
  onUploadProgress: (job, progress) => {
    console.log(`${job.name}: ${progress.percent}%`);
    updateProgressBar(progress.percent);
  },
  onUploadCompleted: (job) => {
    console.log('All uploads complete');
  },
  onVideosCreated: (videoKeys) => {
    console.log('Created video keys:', videoKeys);
    // Save videoKeys to your backend for tracking
  },
  onUploadFailed: (job, error) => {
    console.error(`Upload failed: ${error.message}`);
  },
});

// From <input type="file" multiple>
const fileInput = document.getElementById('fileInput') as HTMLInputElement;
fileInput.addEventListener('change', async () => {
  if (fileInput.files && fileInput.files.length > 0) {
    await uploadManager.addUploadJobs(fileInput.files);
    await uploadManager.start();
  }
});
```

### Upload with Custom Metadata

```typescript
import { VideoUploadManager, VideoFileObject } from '@byteark/video-upload-sdk';

const videoFiles: VideoFileObject[] = [
  {
    file: selectedFile,
    videoMetadata: {
      title: 'My Video Title',
      tags: 'tutorial,demo',
    },
  },
];

await uploadManager.addUploadJobs(videoFiles);
await uploadManager.start();
```

### Pause / Resume / Cancel

```typescript
const queue = uploadManager.getJobQueue();
const jobId = queue[0].uploadId;

// Pause a specific upload
await uploadManager.pauseUploadById(jobId);

// Resume it later
await uploadManager.resumeUploadById(jobId);

// Or cancel it entirely (cannot be resumed)
await uploadManager.cancelUploadById(jobId);

// Cancel all uploads
await uploadManager.cancelAll();
```

### React Example

```tsx
import { useState, useRef } from 'react';
import { VideoUploadManager, UploadProgress } from '@byteark/video-upload-sdk';

function VideoUploader() {
  const [progress, setProgress] = useState(0);
  const [isUploading, setIsUploading] = useState(false);
  const managerRef = useRef<VideoUploadManager | null>(null);

  const getManager = () => {
    if (!managerRef.current) {
      managerRef.current = new VideoUploadManager({
        serviceName: 'byteark.stream',
        formId: process.env.NEXT_PUBLIC_BYTEARK_FORM_ID!,
        formSecret: process.env.NEXT_PUBLIC_BYTEARK_FORM_SECRET!,
        projectKey: process.env.NEXT_PUBLIC_BYTEARK_PROJECT_KEY!,
        onUploadProgress: (_job, progress: UploadProgress) => {
          setProgress(progress.percent);
        },
        onUploadCompleted: () => {
          setIsUploading(false);
          setProgress(100);
        },
        onUploadFailed: (_job, error) => {
          setIsUploading(false);
          console.error('Upload failed:', error);
        },
        onVideosCreated: (videoKeys) => {
          // Send videoKeys to your backend API
          fetch('/api/videos', {
            method: 'POST',
            body: JSON.stringify({ videoKeys }),
          });
        },
      });
    }
    return managerRef.current;
  };

  const handleFileChange = async (e: React.ChangeEvent<HTMLInputElement>) => {
    if (e.target.files && e.target.files.length > 0) {
      const manager = getManager();
      await manager.addUploadJobs(e.target.files);
      setIsUploading(true);
      await manager.start();
    }
  };

  return (
    <div>
      <input type="file" accept="video/*" onChange={handleFileChange} disabled={isUploading} />
      {isUploading && <progress value={progress} max={100} />}
    </div>
  );
}
```

## Migration Notes (v1.3+)

- `authorizationToken` removed from SDK options
- `addUploadJob()` (singular) replaced with `addUploadJobs()` (plural) supporting batch uploads
- SDK now automatically creates video objects on the service
- Form upload credentials (formId, formSecret) are required

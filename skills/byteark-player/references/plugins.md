# Plugins

All plugins are configured via the `plugins` option object. The configuration is identical across all frameworks (HTML/CDN, React, Vue, Angular).

```typescript
{
  plugins: {
    bytearkAds: { /* ... */ },
    bytearkLighthouse: { /* ... */ },
    bytearkStoryboard: { /* ... */ },
    bytearkVolumeBooster: { /* ... */ },
    bytearkRetentionChart: { /* ... */ },
    bytearkShaka: { /* ... */ },
    vr: { /* ... */ }
  }
}
```

## Table of Contents

- [bytearkAds (Advertising)](#bytearkads-advertising)
- [bytearkLighthouse (Analytics)](#bytearklighthouse-analytics)
- [bytearkStoryboard (Thumbnail Previews)](#bytearkstoryboard-thumbnail-previews)
- [bytearkVolumeBooster (Volume Amplification)](#bytearkvolumebooster-volume-amplification)
- [bytearkRetentionChart (Retention Overlay)](#bytearkretentionchart-retention-overlay)
- [bytearkShaka (DRM)](#bytearkshaka-drm)
- [vr (VR/360 Video)](#vr-vr360-video)

## bytearkAds (Advertising)

Ad playback via Google IMA SDK or Castoola integration. Supports pre-roll, mid-roll, and post-roll ads with VAST/VPAID.

### Options

```typescript
interface ByteArkAdsPluginOptions {
  adTagUrl?: string              // VAST ad tag URL (single ad)
  adsResponse?: string           // Inline VAST 2.0 XML
  integration?: 'google-ima' | 'castoola'  // Ad integration backend
  showAdMarker?: boolean         // Show ad markers on progress bar
  showControlsForJSAds?: boolean // Show controls during JS-based ads
  adTagParameters?: Record<string, string>  // Extra query params appended to ad tag URLs
  ads?: Array<{
    adTagUrl?: string
    adsResponse?: string
    time: number | string        // When to play the ad
  }>
  contribAds?: unknown           // videojs-contrib-ads options
  googleIma?: {
    imaSdkSettings?: unknown
    adsRenderingSettings?: unknown
    adsRequestSettings?: unknown
  }
}
```

### Ad Timing

The `time` field in the `ads` array supports:

| Value | Description |
|-------|-------------|
| `0` or `'pre'` | Pre-roll (before content) |
| `-1` or `'post'` | Post-roll (after content) |
| `30` | Mid-roll at 30 seconds |
| `'00:01:30'` | Mid-roll at timecode |
| `'50%'` | Mid-roll at 50% of duration |

### Ad Tag Macros

Macros in `adTagUrl` are automatically replaced at runtime.

**Google IMA macros:**

| Macro | Description |
|-------|-------------|
| `[url]` | Current page URL |

**Castoola macros:**

| Macro | Alias | Description |
|-------|-------|-------------|
| `[device_type]` | `[dt]` | Device type |
| `[operating_system]` | `[os]` | Operating system |
| `[content_id]` | `[cid]` | Content/video ID |
| `[content_name]` | `[cnam]` | Content/video name |
| `[genre]` | `[gnr]` | Content genre |

When `adTagParameters` is set, its key-value pairs are appended as query parameters to all ad tag URLs. If a parameter already exists in the URL, `adTagParameters` takes precedence.

### Ad Events

All ad events are prefixed with `ads-`. Listen via `player.on('ads-*', ...)`.

| Event | Description |
|-------|-------------|
| `ads-ready` | Ad framework ready |
| `ads-ad-started` | Ad playback started |
| `ads-ad-ended` | Ad playback ended |
| `ads-pause` | Ad paused |
| `ads-play` | Ad resumed |
| `ads-first-quartile` | Ad reached 25% |
| `ads-midpoint` | Ad reached 50% |
| `ads-third-quartile` | Ad reached 75% |
| `ads-complete` | Ad completed (100%) |
| `ads-click` | Ad clicked |
| `ads-impression` | Ad impression recorded |
| `ads-error` | Ad error occurred |
| `ads-skipped` | Ad skipped by user |
| `ads-all-pods-completed` | All ad pods completed |
| `ads-content-pause-requested` | Content pause for ad break |
| `ads-content-resume-requested` | Content resume after ad break |
| `ads-loaded` | Ad creative loaded |
| `ads-volume-change` | Ad volume changed |

### Autoplay Muted Ads

Set `autoplayadsmuted: true` at the player options level (not inside `plugins.bytearkAds`):

```typescript
{
  autoplayadsmuted: true,
  plugins: {
    bytearkAds: {
      adTagUrl: 'https://example.com/vast.xml'
    }
  }
}
```

### Example: Multiple Ad Breaks

```typescript
{
  plugins: {
    bytearkAds: {
      showAdMarker: true,
      ads: [
        { adTagUrl: 'https://example.com/preroll.xml', time: 'pre' },
        { adTagUrl: 'https://example.com/midroll.xml', time: 30 },
        { adTagUrl: 'https://example.com/postroll.xml', time: 'post' }
      ]
    }
  }
}
```

### Ad Error Codes

Ad-related errors use the `13xxxxxx` detail code prefix (Google IMA SDK).

## bytearkLighthouse (Analytics)

Viewing analytics and playback monitoring. Requires `projectId` and source-level `title` + `videoId`.

### Options

```typescript
interface ByteArkLighthousePluginOptions {
  projectId: string                    // Required: ByteArk project ID
  debug?: boolean                      // Enable debug logging
  playbackStuckUi?: 'auto' | 'on' | 'off'  // Stuck playback UI
  checkPlaybackStuckTimeInterval?: number    // Check interval (ms)
}
```

### Source Metadata

Each source can include analytics metadata via the `lighthouse` field:

```typescript
{
  sources: [{
    src: 'https://example.com/video.m3u8',
    type: 'application/x-mpegURL',
    title: 'My Video',          // Required for Lighthouse
    videoId: 'video-123',       // Required for Lighthouse
    lighthouse: {
      user: {
        userId: 'user-456',
        age: '25',
        country: 'TH',
        city: 'Bangkok',
        gender: 'male',
        subscriptionPlan: 'premium',
        accountCreationDate: '2024-01-01'
      },
      video: {
        videoTitle: 'My Video',
        seriesId: 'series-1',
        seriesTitle: 'My Series',
        season: '1',
        episode: '1',
        duration: '3600',
        publishedDate: '2024-06-01',
        genres: 'drama',
        rating: 'PG-13'
      },
      custom: {
        d1: 'custom-dimension-1',
        d2: 'custom-dimension-2'
        // Up to d10
      }
    }
  }]
}
```

### Example

```typescript
{
  plugins: {
    bytearkLighthouse: {
      projectId: 'my-project-id',
      debug: false
    }
  },
  sources: [{
    src: 'https://example.com/video.m3u8',
    type: 'application/x-mpegURL',
    title: 'Big Buck Bunny',
    videoId: 'TZyZheqEJUwC'
  }]
}
```

## bytearkStoryboard (Thumbnail Previews)

Displays thumbnail previews on the seekbar when hovering. Uses sprite sheets for efficient loading.

### Options

```typescript
interface ByteArkStoryboardPluginOptions {
  width?: number                    // Thumbnail width
  height?: number                   // Thumbnail height
  defaultStoryboardSize?: string    // Default size preset
  autoDiscoverStoryboard?: boolean  // Auto-discover from stream
}
```

### Example

```typescript
{
  plugins: {
    bytearkStoryboard: {
      autoDiscoverStoryboard: true
    }
  }
}
```

When using ByteArk-hosted streams, storyboard sprites are typically auto-discovered from the HLS manifest. Set `autoDiscoverStoryboard: true` for this behavior.

## bytearkVolumeBooster (Volume Amplification)

Amplifies audio volume beyond the browser's native 100% limit using the Web Audio API.

**Browser support:** Chrome, Firefox, Edge. Not supported in Safari (no Web Audio `GainNode` on media elements).

### Options

```typescript
interface ByteArkVolumeBoosterPluginOptions {
  debug?: boolean
  multiplier?: number  // Max volume multiplier (default: 3, i.e. up to 300%)
}
```

### Example

```typescript
{
  plugins: {
    bytearkVolumeBooster: {
      multiplier: 3
    }
  }
}
```

## bytearkRetentionChart (Retention Overlay)

Displays a viewer retention chart overlay on the seekbar, showing where viewers drop off.

### Options

```typescript
interface ByteArkRetentionChartPluginOptions {
  [key: string]: unknown
}
```

### Example

```typescript
{
  plugins: {
    bytearkRetentionChart: {}
  }
}
```

The retention data is typically provided by ByteArk's analytics backend and rendered as an overlay on the progress bar.

## bytearkShaka (DRM)

Enables DRM playback using Shaka Player as the underlying engine. Supports Widevine (Chrome, Firefox, Edge, Android) and FairPlay (Safari, iOS).

**Requirements:** HTTPS is required for all DRM playback. The page must be served over HTTPS.

### Options

```typescript
{
  plugins: {
    bytearkShaka: {}
  }
}
```

Enable the plugin with an empty object. DRM configuration is specified per-source in the `sources` array. See [api-reference.md](api-reference.md#drm-source-configuration) for Widevine and FairPlay source fields.

### Example

```typescript
{
  plugins: {
    bytearkShaka: {}
  },
  sources: [{
    src: 'https://example.com/drm-video.mpd',
    type: 'application/dash+xml',
    title: 'DRM Video',
    drm: {
      widevine: {
        url: 'https://license.example.com/widevine'
      },
      fairplay: {
        certificateUrl: 'https://license.example.com/fairplay/cert',
        processSpcUrl: 'https://license.example.com/fairplay/license'
      }
    }
  }]
}
```

## vr (VR/360 Video)

Enables VR and 360-degree video playback with WebGL rendering. Supports multiple projection types including equirectangular, cubemap, and 180-degree formats.

### Projection Types

| Value | Description |
|-------|-------------|
| `'360'` | Equirectangular 360 (default) |
| `'360_LR'` | 360 side-by-side stereoscopic |
| `'360_TB'` | 360 top-bottom stereoscopic |
| `'360_CUBE'` | 360 cubemap |
| `'180'` | 180-degree video |
| `'180_LR'` | 180 side-by-side stereoscopic |
| `'180_MONO'` | 180 monoscopic |
| `'EAC'` | Equi-angular cubemap |
| `'EAC_LR'` | EAC side-by-side stereoscopic |
| `'NONE'` | Standard flat video (disable VR) |
| `'AUTO'` | Auto-detect from source metadata |
| `'Sphere'` | Spherical projection |
| `'Cube'` | Cube projection |
| `'equirectangular'` | Alias for `'360'` |

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `projection` | `string` | `'360'` | Projection type (see table above) |
| `motionControls` | `boolean` | `true` | Enable device orientation controls (mobile gyroscope) |
| `forceCardboard` | `boolean` | `false` | Force Google Cardboard VR mode |
| `sphereDetail` | `number` | `32` | Sphere geometry detail level (higher = smoother) |
| `omnitone` | `boolean` | `false` | Enable spatial audio via Omnitone |
| `omnitoneOptions` | `object` | - | Options passed to Omnitone library |
| `disableIOSNativeFullscreen` | `boolean` | `true` | Disable iOS native fullscreen (recommended for VR) |
| `debug` | `boolean` | `false` | Enable debug logging |

### Required Player Options

VR content requires these player-level options:

| Option | Value | Reason |
|--------|-------|--------|
| `disablePictureInPicture` | `true` | PiP does not support WebGL rendering |
| `crossorigin` | `'anonymous'` | Required for WebGL texture loading |

**Important:** Set the video source via `player.src()` inside the `onReady` callback rather than in the initial options, to ensure the VR plugin initializes before the source loads.

### Browser Support

| Browser | Support |
|---------|---------|
| Chrome (desktop) | Full |
| Firefox (desktop) | Full |
| Edge (Chromium) | Full |
| Safari (macOS) | WebGL only (no WebVR/WebXR) |
| iOS Safari | Gyroscope + touch controls |
| Android Chrome | Full + Cardboard VR |

### Example

```typescript
// Player options
{
  disablePictureInPicture: true,
  crossorigin: 'anonymous',
  plugins: {
    vr: {
      projection: '360',
      motionControls: true,
      forceCardboard: false
    }
  }
}
```

```typescript
// Set source in onReady callback
function onReady(player) {
  player.src([{
    src: 'https://example.com/360-video.m3u8',
    type: 'application/x-mpegURL'
  }])
}
```

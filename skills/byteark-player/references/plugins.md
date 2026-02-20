# Plugins

All plugins are configured via the `plugins` option object. The configuration is identical across all frameworks (HTML/CDN, React, Vue, Angular).

```typescript
{
  plugins: {
    bytearkAds: { /* ... */ },
    bytearkLighthouse: { /* ... */ },
    bytearkStoryboard: { /* ... */ },
    bytearkVolumeBooster: { /* ... */ },
    bytearkRetentionChart: { /* ... */ }
  }
}
```

## Table of Contents

- [bytearkAds (Advertising)](#bytearkads-advertising)
- [bytearkLighthouse (Analytics)](#bytearklighthouse-analytics)
- [bytearkStoryboard (Thumbnail Previews)](#bytearkstoryboard-thumbnail-previews)
- [bytearkVolumeBooster (Volume Amplification)](#bytearkvolumebooster-volume-amplification)
- [bytearkRetentionChart (Retention Overlay)](#bytearkretentionchart-retention-overlay)

## bytearkAds (Advertising)

Google IMA SDK integration for VAST/VPAID ad playback. Supports pre-roll, mid-roll, and post-roll ads.

### Options

```typescript
interface ByteArkAdsPluginOptions {
  adTagUrl?: string              // VAST ad tag URL (single ad)
  adsResponse?: string           // Inline VAST 2.0 XML
  showAdMarker?: boolean         // Show ad markers on progress bar
  showControlsForJSAds?: boolean // Show controls during JS-based ads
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

Amplifies audio volume beyond the browser's native 100% limit.

### Options

```typescript
interface ByteArkVolumeBoosterPluginOptions {
  debug?: boolean
  multiplier: number  // Volume multiplier (e.g. 2 = up to 200%)
}
```

### Example

```typescript
{
  plugins: {
    bytearkVolumeBooster: {
      multiplier: 2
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

---
name: byteark-player
description: ByteArk Player integration for HTML5 video playback. Supports HLS, MP4, DRM (Widevine/FairPlay), adaptive bitrate. Works with HTML/CDN, React, Vue, Angular plus SSR for Next.js and Nuxt.js. Includes plugins for ads (Google IMA/VAST), analytics (Lighthouse), storyboard thumbnails, volume booster, and retention charts. Use when implementing video players, configuring streaming, adding DRM, or integrating video ads with ByteArk.
---

# ByteArk Player

HTML5 video player built on Video.js v7. Supports HLS adaptive bitrate streaming, MP4 playback, DRM content protection (Widevine + FairPlay), and a plugin ecosystem for ads, analytics, thumbnails, and more.

**Cross-framework principle:** React, Vue, and Angular packages are thin wrappers around the same HTML5 player core. ALL features, options, and plugins work identically across every framework — the options object is passed through to the core player. Any feature shown in HTML examples applies to all frameworks by placing the same options in that framework's configuration.

## Framework Selection

Choose the reference file matching the target framework:

| Framework | File | Package |
|-----------|------|---------|
| HTML / CDN | [references/html-cdn.md](references/html-cdn.md) | Script tag |
| React | [references/react.md](references/react.md) | `byteark-player-react` |
| Vue | [references/vue.md](references/vue.md) | `@byteark/byteark-player-vue` |
| Angular | [references/angular.md](references/angular.md) | `@byteark/byteark-player-angular` |

Cross-cutting references (used by all frameworks):

| Topic | File |
|-------|------|
| Player methods, events, errors, DRM, quality levels | [references/api-reference.md](references/api-reference.md) |
| Plugin configuration (Ads, Lighthouse, Storyboard, VR, DRM) | [references/plugins.md](references/plugins.md) |
| Features (autoplay, playlist, share, language, recommendations, etc.) | [references/features.md](references/features.md) |

Read the relevant framework file first, then consult api-reference.md or plugins.md as needed.

## Installation Quick Reference

**HTML / CDN:**
```html
<script src="https://byteark-sdk.cdn.byteark.com/player-core/v2/byteark-player.min.js"></script>
<link rel="stylesheet" href="https://byteark-sdk.cdn.byteark.com/player-core/v2/byteark-player.min.css">
```

**React:**
```bash
npm install byteark-player-react
```

**Vue:**
```bash
npm install @byteark/byteark-player-vue
```

**Angular:**
```bash
npm install @byteark/byteark-player-angular
```

## Core Configuration Options

All frameworks share these options. In React they are passed as individual props; in Vue/Angular they are fields in the `options` object.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `autoplay` | `boolean \| 'muted' \| 'play' \| 'any' \| 'viewable' \| 'focus'` | `true` | Autoplay behavior (see [features.md](references/features.md#autoplay)) |
| `aspectRatio` | `string` | - | Aspect ratio for fluid mode (e.g. `'16:9'`) |
| `autoplayadsmuted` | `boolean` | - | Autoplay ads muted |
| `autoSeekToLiveEdge` | `boolean` | - | Auto-seek to live edge for live streams |
| `closedCaptionButton` | `boolean` | - | Show closed caption button |
| `controls` | `boolean` | `true` | Show player controls |
| `fill` | `boolean` | - | Fill container layout mode |
| `fluid` | `boolean` | - | Fluid responsive layout mode |
| `html5` | `object` | - | HTML5 tech config (hlsjs xhrSetup, etc.) |
| `liveConcurrent` | `{ url: string; minValue?: number }` | - | Live concurrent viewers config |
| `liveui` | `boolean` | - | Enable live UI controls |
| `loop` | `boolean` | - | Loop playback |
| `menu` | `ByteArkPlayerContextMenuItem[]` | - | Custom context menu items |
| `muted` | `boolean` | - | Start muted |
| `playbackRate` | `number` | `1.0` | Initial playback rate |
| `playbackRates` | `number[]` | - | Available playback rate options |
| `playsinline` | `boolean` | `true` | Inline playback on iOS |
| `plugins` | `ByteArkPlayerPlugins` | - | Plugin configuration (see [plugins.md](references/plugins.md)) |
| `poster` | `string` | - | Poster image URL |
| `preload` | `'none' \| 'metadata' \| 'auto'` | - | Preload behavior |
| `responsive` | `boolean` | - | Auto show/hide controls based on size |
| `seekButtons` | `boolean` | `false` | Show 10-second seek buttons |
| `share` | `{ url: string; listener: (type: string) => void }` | - | Share button config (see [features.md](references/features.md#share-button)) |
| `skipIntroButton` | `{ time: number }` | - | Skip intro button at given time |
| `sources` | `ByteArkPlayerSource[]` | - | Video sources array |
| `autoRotate` | `boolean` | `false` | Auto landscape on fullscreen (mobile only) |
| `crossorigin` | `string` | - | CORS setting (`'anonymous'`); required for VR |
| `disablePictureInPicture` | `boolean` | `false` | Disable Picture-in-Picture |
| `enableNextClipUI` | `boolean` | `false` | Show "next clip" countdown between playlist items |
| `language` | `string` | `'en'` | UI language (`'en'` or `'th'`) |
| `languages` | `object` | - | Override UI text strings (see [features.md](references/features.md#language--localization)) |
| `playlist` | `PlaylistItem[]` | - | Playlist items (see [features.md](references/features.md#playlist)) |
| `playlistIndex` | `number` | `0` | Starting playlist item index |
| `playlistRepeat` | `boolean` | `false` | Loop playlist after last item |
| `recommendations` | `RecommendationItem[]` | - | End-of-video suggestions (see [features.md](references/features.md#recommendations)) |
| `volume` | `number` | - | Initial volume (0-1) |
| `errors` | `Record<string, { imageUrl: string; message: string }>` | - | Custom error screens keyed by HTTP status code (see [features.md](references/features.md#error-display)) |

## Source Object

```typescript
interface ByteArkPlayerSource {
  src: string                  // Video URL (required)
  type: string                 // MIME type (required)
  title?: string               // Displayed title
  subtitle?: string            // Subtitle text
  videoId?: string             // Video ID (required for Lighthouse analytics)
  poster?: string              // Per-source poster image
  lighthouse?: object          // Lighthouse source metadata (see plugins.md)
}
```

### Common MIME Types

| Type | MIME |
|------|------|
| HLS | `application/x-mpegURL` |
| MP4 | `video/mp4` |

## Basic Usage (HTML)

```html
<div id="player"></div>
<script>
  var player = bytearkPlayer('player', {
    autoplay: 'any',
    fluid: true,
    aspectRatio: '16:9',
    sources: [{
      src: 'https://example.com/video.m3u8',
      type: 'application/x-mpegURL',
      title: 'My Video'
    }]
  })
</script>
```

## Basic Usage (React)

```tsx
import { ByteArkPlayerContainer } from 'byteark-player-react'

<ByteArkPlayerContainer
  autoplay="any"
  fluid
  aspectRatio="16:9"
  sources={[{
    src: 'https://example.com/video.m3u8',
    type: 'application/x-mpegURL',
    title: 'My Video'
  }]}
/>
```

## Error Handling Overview

Player errors follow a structured code system. See [references/api-reference.md](references/api-reference.md) for full details.

| Code Range | Category |
|------------|----------|
| 1000-1002 | Player initialization |
| 2000-2xxx | Media/HTTP network errors |
| 3000 | Unsupported format |
| 4000 | DRM errors |

Container-level errors (loading/setup failures) use codes like `ERROR_BYTEARK_PLAYER_*_100001` through `100004`.

Detail code prefixes: `10xxxxxx` (Core), `12xxxxxx` (HLS.js), `14xxxxxx` (Shaka), `13xxxxxx` (IMA).

## Common Patterns

### Autoplay with Muted Fallback

Use `autoplay: 'any'` -- the player will attempt unmuted autoplay first, then fall back to muted autoplay if the browser blocks it.

### Live Streaming

```typescript
{
  liveui: true,
  autoSeekToLiveEdge: true,
  sources: [{
    src: 'https://example.com/live.m3u8',
    type: 'application/x-mpegURL'
  }]
}
```

### Audio Only

Pass an audio HLS or MP4 source. The player renders controls without a video display area:

```typescript
{
  controls: true,
  sources: [{
    src: 'https://example.com/audio.m3u8',
    type: 'application/x-mpegURL'
  }]
}
```

### DRM Content

Check browser DRM support with `isBrowserSupportDrm()` (exported from all framework packages). Returns `{ widevine: boolean, fairplay: boolean }`. See [references/api-reference.md](references/api-reference.md) for the DRM matrix and configuration.

### SSR (Server-Side Rendering)

ByteArk Player requires browser APIs and cannot render on the server.

- **Next.js**: Use `dynamic(() => import(...), { ssr: false })`. See [references/react.md](references/react.md).
- **Nuxt.js**: Use `<ClientOnly>` wrapper or `.client.vue` convention. See [references/vue.md](references/vue.md).
- **Angular**: SSR is handled automatically via `isPlatformBrowser()` check. See [references/angular.md](references/angular.md).

### Playlist

```typescript
{
  playlistRepeat: true,
  enableNextClipUI: true,
  playlist: [
    { title: 'Ep 1', src: 'https://example.com/ep1.m3u8', type: 'application/x-mpegURL' },
    { title: 'Ep 2', src: 'https://example.com/ep2.m3u8', type: 'application/x-mpegURL' }
  ]
}
```

See [references/features.md](references/features.md#playlist) for full playlist API, events, and item shape.

### VR / 360 Video

```typescript
{
  disablePictureInPicture: true,
  crossorigin: 'anonymous',
  plugins: { vr: { projection: '360', motionControls: true } }
}
```

Set the source via `player.src()` in the `onReady` callback. See [references/plugins.md](references/plugins.md#vr-vr360-video) for all projection types and options.

### Recommendations

```typescript
{
  recommendations: [
    { title: 'Next Video', poster: 'https://example.com/thumb.jpg', url: 'https://example.com/next' }
  ]
}
```

See [references/features.md](references/features.md#recommendations) for the full recommendation item shape.

### Custom XHR Headers (Authentication)

All frameworks support `html5.hlsjs.xhrSetup` for sending credentials or custom headers with media requests:

```typescript
{
  html5: {
    hlsjs: {
      xhrSetup: (xhr: XMLHttpRequest, url: string) => {
        xhr.withCredentials = true
      }
    }
  }
}
```

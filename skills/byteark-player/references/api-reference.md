# API Reference

## Table of Contents

- [Player Methods](#player-methods)
- [Event Subscription](#event-subscription)
- [Events](#events)
- [Error Handling](#error-handling)
- [Error Codes](#error-codes)
- [Quality Levels API](#quality-levels-api)
- [DRM](#drm)
- [Browser Compatibility](#browser-compatibility)

## Player Methods

ByteArk Player extends Video.js `VideoJsPlayer`. All Video.js methods are available plus ByteArk-specific additions.

### Core Video.js Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `play()` | `() => Promise<void>` | Start playback |
| `pause()` | `() => void` | Pause playback |
| `paused()` | `() => boolean` | Check if paused |
| `src()` | `(source?: ByteArkPlayerSource[]) => void \| string` | Get or set source |
| `duration()` | `() => number` | Get duration in seconds |
| `currentTime()` | `(seconds?: number) => number` | Get or set current time |
| `volume()` | `(level?: number) => number` | Get or set volume (0-1) |
| `muted()` | `(muted?: boolean) => boolean` | Get or set muted state |
| `playbackRate()` | `(rate?: number) => number` | Get or set playback rate |
| `isFullscreen()` | `() => boolean` | Check fullscreen state |
| `requestFullscreen()` | `() => Promise<void>` | Enter fullscreen |
| `exitFullscreen()` | `() => void` | Exit fullscreen |
| `requestPictureInPicture()` | `() => Promise<PictureInPictureWindow>` | Enter PiP |
| `exitPictureInPicture()` | `() => Promise<void>` | Exit PiP |
| `dispose()` | `() => void` | Destroy player and free resources |
| `error()` | `() => MediaError \| null` | Get current error |

### ByteArk-Specific Methods

| Method | Signature | Description |
|--------|-----------|-------------|
| `info()` | `() => ByteArkPlayerInfo` | Player version, hash, plugins, options |
| `qualityLevels()` | `() => ByteArkPlayerQualityLevelItem[]` | Available quality levels |
| `qualityLevel()` | `(index?: number, immediately?: boolean) => void \| number` | Get or set quality level |
| `hasQualityLevels()` | `() => boolean` | Check if quality levels available |
| `isAutoQualityLevel()` | `() => boolean` | Check if auto quality active |
| `skipIntroTime()` | `(time: number) => void` | Skip to time after intro |
| `playAd()` | `(adTagUrl: string) => void` | Play an ad (requires ads plugin) |
| `pauseAd()` | `() => void` | Pause current ad |
| `skipAd()` | `() => void` | Skip current ad |
| `getAdMetadata()` | `() => unknown` | Get current ad metadata |
| `getAdBlock()` | `() => boolean` | Check if ad blocker detected |

## Event Subscription

```typescript
// Listen to an event
player.on('play', () => { /* ... */ })

// Listen once
player.one('ended', () => { /* ... */ })

// Remove listener
const handler = () => { /* ... */ }
player.on('pause', handler)
player.off('pause', handler)
```

## Events

### Playback Events

| Event | Description |
|-------|-------------|
| `ready` | Player initialized and ready |
| `firstplay` | First playback started |
| `play` | Playback started or resumed |
| `pause` | Playback paused |
| `ended` | Playback reached the end |
| `timeupdate` | Current time changed (fires continuously) |
| `seeking` | Seek operation started |
| `seeked` | Seek operation completed |
| `waiting` | Waiting for data to resume |
| `playing` | Playback started after waiting/buffering |
| `stalled` | Data transfer stalled |
| `ratechange` | Playback rate changed |

### Loading Events

| Event | Description |
|-------|-------------|
| `loadstart` | Loading started |
| `loadedmetadata` | Metadata loaded (duration, dimensions) |
| `loadeddata` | First frame loaded |
| `canplay` | Enough data to start playback |
| `canplaythrough` | Enough data to play through without buffering |
| `progress` | Data download progress |
| `durationchange` | Duration changed |

### UI Events

| Event | Description |
|-------|-------------|
| `fullscreenchange` | Fullscreen state changed |
| `volumechange` | Volume or muted state changed |
| `enterpictureinpicture` | Entered Picture-in-Picture |
| `leavepictureinpicture` | Left Picture-in-Picture |
| `resize` | Player dimensions changed |
| `texttrackchange` | Text track changed |

### Error Events

| Event | Description |
|-------|-------------|
| `error` | Playback error occurred |

## Error Handling

### Error Object Structure

```typescript
interface ByteArkPlayerError {
  code: string
  message: string
  fullErrorCode: string
  errorDetailCode: string
  originalError: Error
}
```

### Listening for Errors

```typescript
player.on('error', () => {
  const error = player.error()
  console.error('Player error:', error)
})
```

### Container Error Classes

These errors are thrown by the framework container components (React/Vue/Angular):

| Error Class | Code | Description |
|-------------|------|-------------|
| `LoadPlayerResourceError` | `ERROR_BYTEARK_PLAYER_*_100001` | Failed to load player JS/CSS from CDN |
| `SetupPlayerOptionsError` | `ERROR_BYTEARK_PLAYER_*_100002` | Failed to setup player options |
| `SetupPlayerError` | `ERROR_BYTEARK_PLAYER_*_100003` | Failed to setup player |
| `CreatePlayerError` | `ERROR_BYTEARK_PLAYER_*_100004` | Failed to create player instance |

Container errors include `messageSecondary` (default: "Please refresh the page to try again.").

### Custom Error Screens

```typescript
{
  errors: {
    'ERROR_CODE_HERE': {
      imageUrl: 'https://example.com/error-image.png',
      message: 'Custom error message'
    }
  }
}
```

## Error Codes

| Code Range | Category | Description |
|------------|----------|-------------|
| 1000-1002 | Player | Player initialization/setup errors |
| 2000-2xxx | Media/HTTP | Network and HTTP errors during media loading |
| 3000 | Format | Unsupported media format |
| 4000 | DRM | DRM license acquisition/playback errors |

### Detail Code Prefixes

| Prefix | Source |
|--------|--------|
| `10xxxxxx` | Core player |
| `12xxxxxx` | HLS.js engine |
| `14xxxxxx` | Shaka Player engine |
| `13xxxxxx` | Google IMA SDK (ads) |

## Quality Levels API

```typescript
interface ByteArkPlayerQualityLevelItem {
  name: string    // e.g. "720p", "1080p", "Auto"
  level: number   // Level index
  width?: number  // Pixel width
  height?: number // Pixel height
  url: string     // Stream URL for this level
}
```

### Usage

```typescript
// Get all levels
const levels = player.qualityLevels()

// Check availability
if (player.hasQualityLevels()) {
  // Set specific quality
  player.qualityLevel(2)

  // Get current level index
  const currentLevel = player.qualityLevel()

  // Check if auto quality
  const isAuto = player.isAutoQualityLevel()
}
```

### Setting Auto Quality

Pass `-1` or no argument to switch back to auto quality selection:

```typescript
player.qualityLevel(-1)
```

## DRM

### Checking DRM Support

All framework packages export `isBrowserSupportDrm()`:

```typescript
import { isBrowserSupportDrm } from 'byteark-player-react'
// or from '@byteark/byteark-player-vue'
// or from '@byteark/byteark-player-angular'

const drmSupport = await isBrowserSupportDrm()
// Returns: { widevine: boolean, fairplay: boolean }
// Throws Error('Browser does not support DRM') if neither supported
```

For CDN usage:

```javascript
const drmSupport = await window.bytearkPlayer.isBrowserSupportDrm()
```

### Supported DRM Systems

| DRM System | Key System | Browsers |
|------------|-----------|----------|
| Widevine | `com.widevine.alpha` | Chrome, Firefox, Edge, Android |
| FairPlay | `com.apple.fps.3_0` / `2_0` / `1_0` | Safari, iOS Safari |

### Tested Video Capabilities

- `video/mp4; codecs="avc1.42E01E"`
- `video/webm; codecs="vp8"`

## Browser Compatibility

### Desktop

| Browser | Minimum Version |
|---------|----------------|
| Chrome | 58+ |
| Firefox | 52+ |
| Safari | 14+ |
| Edge | 79+ (Chromium) |

### Mobile

| Browser | Minimum Version |
|---------|----------------|
| iOS Safari | 12+ |
| Android Chrome | 58+ |

### DRM Matrix

| Browser | Widevine | FairPlay |
|---------|----------|----------|
| Chrome (desktop/Android) | Yes | No |
| Firefox | Yes | No |
| Edge (Chromium) | Yes | No |
| Safari (macOS) | No | Yes |
| iOS Safari | No | Yes |

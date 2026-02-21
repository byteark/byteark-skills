# Features

All features documented here work identically across HTML/CDN, React, Vue, and Angular. The React, Vue, and Angular packages are thin wrappers around the same HTML5 player core — they pass the options object through unchanged. Examples below show the options object only; apply it to any framework using that framework's conventions.

## Table of Contents

- [Autoplay](#autoplay)
- [Context Menu](#context-menu)
- [Share Button](#share-button)
- [Skip Intro](#skip-intro)
- [Autorotate](#autorotate)
- [Language & Localization](#language--localization)
- [Error Display](#error-display)
- [Playlist](#playlist)
- [Recommendations](#recommendations)
- [Picture-in-Picture](#picture-in-picture)

## Autoplay

Controls how the player starts playback automatically.

| Value | Behavior |
|-------|----------|
| `true` | Attempt unmuted autoplay |
| `false` | No autoplay |
| `'muted'` | Autoplay muted |
| `'play'` | Call `play()` on load |
| `'any'` | Try unmuted, fall back to muted |
| `'viewable'` | Autoplay only when the player is visible in the viewport |
| `'focus'` | Autoplay only when the browser tab is in focus |

**Recommended with ads:** Use `autoplay: 'any'` with `autoplayadsmuted: true` so ads play even if unmuted autoplay is blocked.

```typescript
{
  autoplay: 'any',
  autoplayadsmuted: true,
  plugins: {
    bytearkAds: { adTagUrl: 'https://example.com/vast.xml' }
  }
}
```

## Context Menu

Add custom items to the right-click context menu via the `menu` option.

```typescript
interface ByteArkPlayerContextMenuItem {
  label: string              // Display text
  listener: (player: any) => void  // Click handler
}
```

```typescript
{
  menu: [
    {
      label: 'Report Issue',
      listener: function (player) {
        window.open('https://example.com/report')
      }
    }
  ]
}
```

## Share Button

Display a share button in the control bar. The `share.listener` callback receives the share target type as a string argument.

| Option | Type | Description |
|--------|------|-------------|
| `share.url` | `string` | URL to share |
| `share.listener` | `(type: string) => void` | Called when a share target is clicked |

Supported share targets: `facebook`, `x` (Twitter), `link` (copy URL).

```typescript
{
  share: {
    url: 'https://example.com/video/123',
    listener: function (type) {
      console.log('Shared via:', type)
    }
  }
}
```

## Skip Intro

Show a "Skip Intro" button that appears at a configured time. When clicked, the player jumps ahead using `player.skipIntroTime()`.

| Option | Type | Description |
|--------|------|-------------|
| `skipIntroButton.time` | `number` | Time in seconds when the button appears |

```typescript
{
  skipIntroButton: {
    time: 90
  }
}
```

Programmatic skip: `player.skipIntroTime(90)` jumps to 90 seconds.

## Autorotate

Automatically rotate to landscape when entering fullscreen on mobile devices. Only effective on iOS and Android.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `autoRotate` | `boolean` | `false` | Enable auto landscape rotation on fullscreen |

```typescript
{
  autoRotate: true
}
```

## Language & Localization

Set the player UI language and override specific text strings.

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `language` | `string` | `'en'` | UI language code (`'en'` or `'th'`) |
| `languages` | `object` | - | Override specific text strings |

The `languages` object is keyed by language code, with each value being a map of string keys to translated text.

```typescript
{
  language: 'th',
  languages: {
    th: {
      'Play': 'เล่น',
      'Pause': 'หยุด',
      'Mute': 'ปิดเสียง',
      'Unmute': 'เปิดเสียง',
      'Fullscreen': 'เต็มจอ',
      'Exit Fullscreen': 'ออกจากเต็มจอ',
      'Close': 'ปิด',
      'Quality': 'คุณภาพ',
      'Speed': 'ความเร็ว',
      'Share': 'แชร์',
      'Skip Intro': 'ข้ามอินโทร'
    }
  }
}
```

## Error Display

Customize error screens for specific HTTP status codes. The `errors` object is keyed by HTTP status code (as a string).

| Key | Description |
|-----|-------------|
| `'403'` | Forbidden / access denied |
| `'404'` | Content not found |
| `'410'` | Content removed / gone |
| `'451'` | Unavailable for legal reasons / geo-blocked |

Each error entry:

| Field | Type | Description |
|-------|------|-------------|
| `imageUrl` | `string` | Error illustration URL |
| `message` | `string` | Error message text |

```typescript
{
  errors: {
    '403': {
      imageUrl: 'https://example.com/errors/forbidden.png',
      message: 'You do not have permission to view this content.'
    },
    '404': {
      imageUrl: 'https://example.com/errors/not-found.png',
      message: 'This video could not be found.'
    },
    '410': {
      imageUrl: 'https://example.com/errors/removed.png',
      message: 'This video has been removed.'
    },
    '451': {
      imageUrl: 'https://example.com/errors/geo.png',
      message: 'This content is not available in your region.'
    }
  }
}
```

## Playlist

Play a sequence of videos with automatic advancement. The player shows next/previous controls and a playlist UI.

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `playlist` | `PlaylistItem[]` | - | Array of playlist items |
| `playlistIndex` | `number` | `0` | Starting item index |
| `playlistRepeat` | `boolean` | `false` | Loop back to first item after last |
| `enableNextClipUI` | `boolean` | `false` | Show "next clip" countdown overlay between items |

### Playlist Item Shape

```typescript
interface PlaylistItem {
  title: string                // Video title
  src: string                  // Video URL
  type: string                 // MIME type
  poster?: string              // Poster image URL
  videoId?: string             // Video ID (for analytics)
}
```

### Playlist Methods

See [api-reference.md](api-reference.md#playlist-api) for the full playlist API.

| Method | Signature | Description |
|--------|-----------|-------------|
| `playlist()` | `() => PlaylistItem[]` | Get current playlist |
| `playlist(items)` | `(items: PlaylistItem[]) => void` | Set new playlist |
| `playlist.currentItem()` | `() => number` | Get current item index |
| `playlist.currentItem(index)` | `(index: number) => void` | Jump to item by index |
| `playlist.next()` | `() => void` | Play next item |
| `playlist.previous()` | `() => void` | Play previous item |
| `playlist.first()` | `() => void` | Play first item |
| `playlist.last()` | `() => void` | Play last item |

### Playlist Events

| Event | Description |
|-------|-------------|
| `playlistchange` | Playlist array changed |
| `playlistitemchange` | Current playlist item changed |
| `playlistended` | All playlist items finished (when `playlistRepeat` is false) |

### Example

```typescript
{
  playlistRepeat: true,
  enableNextClipUI: true,
  playlist: [
    {
      title: 'Episode 1',
      src: 'https://example.com/ep1.m3u8',
      type: 'application/x-mpegURL',
      poster: 'https://example.com/ep1-poster.jpg'
    },
    {
      title: 'Episode 2',
      src: 'https://example.com/ep2.m3u8',
      type: 'application/x-mpegURL',
      poster: 'https://example.com/ep2-poster.jpg'
    }
  ]
}
```

## Recommendations

Show content suggestions at the end of video playback. Displayed as a grid overlay when the video ends.

### Recommendation Item Shape

```typescript
interface RecommendationItem {
  title: string                    // Display title
  poster: string                   // Thumbnail image URL
  url?: string                     // Navigate to URL on click
  listener?: () => void            // Custom click handler (alternative to url)
}
```

If both `url` and `listener` are provided, `listener` takes precedence.

### Example

```typescript
{
  recommendations: [
    {
      title: 'Related Video 1',
      poster: 'https://example.com/thumb1.jpg',
      url: 'https://example.com/watch/video-1'
    },
    {
      title: 'Related Video 2',
      poster: 'https://example.com/thumb2.jpg',
      listener: function () {
        loadVideo('video-2')
      }
    }
  ]
}
```

## Picture-in-Picture

Picture-in-Picture (PiP) is enabled by default on supported browsers. The player shows a PiP button in the control bar.

To disable PiP:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `disablePictureInPicture` | `boolean` | `false` | Hide PiP button and disable PiP |

```typescript
{
  disablePictureInPicture: true
}
```

**Note:** VR/360 content requires `disablePictureInPicture: true` because PiP does not support WebGL rendering. See [plugins.md](plugins.md#vr-vr360-video) for VR setup.

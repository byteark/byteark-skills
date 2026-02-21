# HTML / CDN Usage

## Table of Contents

- [Installation](#installation)
- [Basic Setup](#basic-setup)
- [Responsive Player](#responsive-player)
- [Poster Images](#poster-images)
- [Seek Buttons](#seek-buttons)
- [Closed Captions](#closed-captions)
- [Quality Selection](#quality-selection)
- [Playback Rate](#playback-rate)
- [Picture-in-Picture](#picture-in-picture)
- [Live Streaming](#live-streaming)
- [Audio Only](#audio-only)
- [Custom XHR (Auth Headers)](#custom-xhr-auth-headers)
- [Context Menu](#context-menu)
- [Share Button](#share-button)
- [Skip Intro](#skip-intro)
- [Autorotate](#autorotate)
- [Language](#language)
- [Error Display](#error-display)
- [DRM](#drm)
- [Playlist](#playlist)
- [VR / 360 Video](#vr--360-video)
- [Recommendations](#recommendations)
- [Plugins](#plugins)
- [Multiple Players](#multiple-players)
- [Cleanup](#cleanup)
- [Complete Example](#complete-example)

## Installation

Add the player script and stylesheet to your HTML:

```html
<link rel="stylesheet" href="https://byteark-sdk.cdn.byteark.com/player-core/v2/byteark-player.min.css">
<script src="https://byteark-sdk.cdn.byteark.com/player-core/v2/byteark-player.min.js"></script>
```

With a player slug ID (for managed players):

```html
<script src="https://player.byteark.com/players/{slugId}/libraries/byteark-player.min.js"></script>
<link rel="stylesheet" href="https://player.byteark.com/players/{slugId}/libraries/byteark-player.min.css">
```

## Basic Setup

```html
<div id="player-container"></div>

<script>
  var player = bytearkPlayer('player-container', {
    autoplay: true,
    controls: true,
    sources: [{
      src: 'https://example.com/video.m3u8',
      type: 'application/x-mpegURL',
      title: 'My Video'
    }]
  })
</script>
```

Initialize with a DOM element instead of an ID:

```javascript
var container = document.getElementById('player-container')
var player = bytearkPlayer(container, options)
```

## Responsive Player

Use `fluid` with `aspectRatio` to make the player responsive:

```javascript
var player = bytearkPlayer('player-container', {
  fluid: true,
  aspectRatio: '16:9',
  sources: [{ src: '...', type: 'application/x-mpegURL' }]
})
```

## Poster Images

```javascript
{
  poster: 'https://example.com/poster.jpg',
  sources: [{
    src: '...',
    type: 'application/x-mpegURL',
    poster: 'https://example.com/poster.jpg'  // Per-source poster
  }]
}
```

## Seek Buttons

Add 10-second forward/backward seek buttons:

```javascript
{
  seekButtons: true,
  sources: [{ /* ... */ }]
}
```

## Closed Captions

Enable the CC button and provide text tracks:

```javascript
{
  closedCaptionButton: true,
  sources: [{ src: '...', type: 'application/x-mpegURL' }]
}
```

Text tracks embedded in HLS manifests are auto-detected.

## Quality Selection

Quality levels are automatically available for HLS streams with multiple renditions. Use the API to control programmatically:

```javascript
player.on('ready', function () {
  if (player.hasQualityLevels()) {
    var levels = player.qualityLevels()
    console.log('Available levels:', levels)
    // Set specific level: player.qualityLevel(2)
  }
})
```

## Playback Rate

```javascript
{
  playbackRates: [0.5, 1, 1.5, 2],
  sources: [{ /* ... */ }]
}
```

## Picture-in-Picture

PiP is enabled by default on supported browsers. No additional configuration needed.

```javascript
// Programmatic control
player.requestPictureInPicture()
player.exitPictureInPicture()

player.on('enterpictureinpicture', function () { /* ... */ })
player.on('leavepictureinpicture', function () { /* ... */ })
```

## Live Streaming

```javascript
{
  liveui: true,
  autoSeekToLiveEdge: true,
  sources: [{
    src: 'https://example.com/live.m3u8',
    type: 'application/x-mpegURL'
  }]
}
```

### Live Concurrent Viewers

```javascript
{
  liveui: true,
  liveConcurrent: {
    url: 'https://example.com/api/concurrent',
    minValue: 0
  }
}
```

## Audio Only

Use MP4 or HLS audio sources:

```javascript
{
  controls: true,
  sources: [{
    src: 'https://example.com/audio.m3u8',
    type: 'application/x-mpegURL'
  }]
}
```

## Custom XHR (Auth Headers)

Send credentials or custom headers with media requests:

```javascript
{
  html5: {
    hlsjs: {
      xhrSetup: function (xhr, url) {
        xhr.withCredentials = true
      }
    }
  },
  sources: [{ /* ... */ }]
}
```

Custom headers:

```javascript
{
  html5: {
    hlsjs: {
      xhrSetup: function (xhr, url) {
        xhr.setRequestHeader('Authorization', 'Bearer ' + token)
      }
    }
  }
}
```

## Context Menu

Add custom items to the right-click menu. See [features.md](features.md#context-menu) for full details.

```javascript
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

Show a share button with configurable URL and click handler. See [features.md](features.md#share-button).

```javascript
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

Display a "Skip Intro" button at a configured time. See [features.md](features.md#skip-intro).

```javascript
{
  skipIntroButton: {
    time: 90
  }
}
```

## Autorotate

Auto-rotate to landscape on fullscreen (mobile only). See [features.md](features.md#autorotate).

```javascript
{
  autoRotate: true
}
```

## Language

Set the player UI language and override text strings. See [features.md](features.md#language--localization).

```javascript
{
  language: 'th',
  languages: {
    th: {
      'Play': 'เล่น',
      'Pause': 'หยุด'
    }
  }
}
```

## Error Display

Customize error screens for HTTP status codes. See [features.md](features.md#error-display).

```javascript
{
  errors: {
    '403': {
      imageUrl: 'https://example.com/errors/forbidden.png',
      message: 'You do not have permission to view this content.'
    },
    '451': {
      imageUrl: 'https://example.com/errors/geo.png',
      message: 'This content is not available in your region.'
    }
  }
}
```

## DRM

Enable DRM with the `bytearkShaka` plugin. Requires HTTPS. See [plugins.md](plugins.md#bytearkshaka-drm) and [api-reference.md](api-reference.md#drm-source-configuration).

```javascript
var player = bytearkPlayer('player-container', {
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
      }
    }
  }]
})
```

## Playlist

Play a sequence of videos. See [features.md](features.md#playlist) for playlist API and events.

```javascript
var player = bytearkPlayer('player-container', {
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
})
```

## VR / 360 Video

Enable VR/360 playback. Set the source in `onReady`. See [plugins.md](plugins.md#vr-vr360-video).

```javascript
var player = bytearkPlayer('player-container', {
  disablePictureInPicture: true,
  crossorigin: 'anonymous',
  plugins: {
    vr: {
      projection: '360',
      motionControls: true
    }
  }
})

player.on('ready', function () {
  player.src([{
    src: 'https://example.com/360-video.m3u8',
    type: 'application/x-mpegURL'
  }])
})
```

## Recommendations

Show content suggestions at the end of playback. See [features.md](features.md#recommendations).

```javascript
{
  recommendations: [
    {
      title: 'Related Video',
      poster: 'https://example.com/thumb.jpg',
      url: 'https://example.com/watch/related'
    }
  ]
}
```

## Plugins

Configure plugins via the `plugins` option. See [plugins.md](plugins.md) for full details.

```javascript
{
  plugins: {
    bytearkAds: {
      adTagUrl: 'https://example.com/vast.xml'
    },
    bytearkLighthouse: {
      projectId: 'my-project'
    },
    bytearkStoryboard: {
      autoDiscoverStoryboard: true
    }
  },
  sources: [{
    src: '...',
    type: 'application/x-mpegURL',
    title: 'My Video',
    videoId: 'video-123'
  }]
}
```

## Multiple Players

Each call to `bytearkPlayer()` creates an independent player instance:

```html
<div id="player-1"></div>
<div id="player-2"></div>

<script>
  var player1 = bytearkPlayer('player-1', { sources: [/* ... */] })
  var player2 = bytearkPlayer('player-2', { sources: [/* ... */] })
</script>
```

## Cleanup

Always call `dispose()` when removing a player to free resources:

```javascript
player.dispose()
```

## Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ByteArk Player</title>
  <link rel="stylesheet" href="https://byteark-sdk.cdn.byteark.com/player-core/v2/byteark-player.min.css">
  <script src="https://byteark-sdk.cdn.byteark.com/player-core/v2/byteark-player.min.js"></script>
</head>
<body>
  <div id="player-container" style="max-width: 960px; margin: 0 auto;"></div>

  <script>
    var player = bytearkPlayer('player-container', {
      autoplay: 'any',
      fluid: true,
      aspectRatio: '16:9',
      controls: true,
      seekButtons: true,
      playbackRates: [0.5, 1, 1.5, 2],
      poster: 'https://stream-image.byteark.com/image/video-cover-480p/7/H/7H6hEZrLH.png',
      sources: [{
        src: 'https://byteark-playertzxedwv.stream-playlist.byteark.com/streams/TZyZheqEJUwC/playlist.m3u8',
        type: 'application/x-mpegURL',
        title: 'Big Buck Bunny',
        videoId: 'TZyZheqEJUwC'
      }],
      plugins: {
        bytearkLighthouse: {
          projectId: 'my-project'
        },
        bytearkStoryboard: {
          autoDiscoverStoryboard: true
        }
      }
    })

    player.on('ready', function () {
      console.log('Player ready')
    })

    player.on('error', function () {
      console.error('Player error:', player.error())
    })
  </script>
</body>
</html>
```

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

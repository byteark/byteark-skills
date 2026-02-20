# React

## Table of Contents

- [Installation](#installation)
- [Basic Usage](#basic-usage)
- [Props](#props)
- [Callback Props](#callback-props)
- [Advanced Props](#advanced-props)
- [TypeScript Types](#typescript-types)
- [Player Instance Access](#player-instance-access)
- [Event Handling](#event-handling)
- [Lazy Loading](#lazy-loading)
- [Custom Placeholder](#custom-placeholder)
- [Custom XHR (Auth Headers)](#custom-xhr-auth-headers)
- [Next.js SSR](#nextjs-ssr)
- [DRM Support Check](#drm-support-check)
- [Complete Example](#complete-example)

## Installation

```bash
npm install byteark-player-react
# or
pnpm add byteark-player-react
```

Peer dependencies: `react`, `react-dom`, `@types/video.js`

## Basic Usage

```tsx
import { ByteArkPlayerContainer } from 'byteark-player-react'

function VideoPlayer() {
  return (
    <ByteArkPlayerContainer
      autoplay="any"
      fluid
      aspectRatio="16:9"
      poster="https://example.com/poster.jpg"
      sources={[{
        src: 'https://example.com/video.m3u8',
        type: 'application/x-mpegURL',
        title: 'My Video',
        videoId: 'video-123'
      }]}
    />
  )
}
```

## Props

All core player options are passed directly as props to `<ByteArkPlayerContainer>`.

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `autoplay` | `boolean \| 'muted' \| 'play' \| 'any'` | `true` | Autoplay behavior |
| `aspectRatio` | `string` | - | Aspect ratio for fluid mode (e.g. `'16:9'`) |
| `controls` | `boolean` | `true` | Show player controls |
| `fill` | `boolean` | - | Fill container layout mode |
| `fluid` | `boolean` | - | Fluid responsive layout mode |
| `loop` | `boolean` | - | Loop playback |
| `muted` | `boolean` | - | Start muted |
| `playbackRate` | `number` | `1.0` | Initial playback rate |
| `playbackRates` | `number[]` | - | Available playback rates |
| `playsinline` | `boolean` | `true` | Inline playback on iOS |
| `poster` | `string` | - | Poster image URL |
| `preload` | `'none' \| 'metadata' \| 'auto'` | - | Preload behavior |
| `responsive` | `boolean` | - | Auto show/hide controls |
| `seekButtons` | `boolean` | `false` | Show 10s seek buttons |
| `sources` | `ByteArkPlayerSource[]` | - | Video sources array |
| `volume` | `number` | - | Initial volume (0-1) |
| `plugins` | `ByteArkPlayerPlugins` | - | Plugin configuration |

See [SKILL.md](../SKILL.md) for the full options table. See [plugins.md](plugins.md) for plugin configuration.

## Callback Props

| Prop | Parameters | Description |
|------|------------|-------------|
| `onPlayerLoaded` | `()` | Player JS/CSS resources loaded |
| `onPlayerLoadError` | `(error: ByteArkPlayerContainerError, originalError)` | Failed to load resources |
| `onPlayerSetup` | `()` | Player options setup complete |
| `onPlayerSetupError` | `(error: ByteArkPlayerContainerError, originalError)` | Failed to setup |
| `onPlayerCreated` | `(player: ByteArkPlayer)` | Player instance created |
| `onReady` | `(player: ByteArkPlayer)` | Player ready for playback |

## Advanced Props

| Prop | Type | Description |
|------|------|-------------|
| `className` | `string` | Custom CSS class on container |
| `lazyload` | `boolean` | Load player on click instead of mount |
| `playerSlugId` | `string` | ByteArk managed player slug ID |
| `playerVersion` | `string` | Player core version (default `'v2'`) |
| `playerEndpoint` | `string` | Custom player CDN endpoint |
| `playerServerEndpoint` | `string` | Custom player server endpoint |
| `playerJsFileName` | `string` | Custom player JS filename |
| `playerCssFileName` | `string` | Custom player CSS filename |
| `createPlaceholderFunction` | `ICreatePlaceholderFunction` | Custom placeholder component |
| `createPlayerFunction` | `ICreatePlayerFunction` | Custom player factory |
| `setupPlayerFunction` | `ISetupPlayerFunction` | Custom setup function |

## TypeScript Types

```typescript
import {
  ByteArkPlayerContainer,
  isBrowserSupportDrm,
} from 'byteark-player-react'

import type {
  ByteArkPlayer,
  ByteArkPlayerSource,
  ByteArkPlayerError,
  ByteArkPlayerOptions,
  ByteArkPlayerPlugins,
  ByteArkPlayerContainerProps,
  ByteArkPlayerInfo,
  ByteArkPlayerQualityLevelItem,
  ByteArkPlayerContextMenuItem,
  AutoplayResult,
  ByteArkAdsPluginOptions,
  ByteArkLighthousePluginOptions,
  ByteArkLighthouseSourceMetadata,
  ByteArkVolumeBoosterPluginOptions,
  ByteArkRetentionChartPluginOptions,
  ByteArkStoryboardPluginOptions,
  ICreatePlaceholderFunction,
  ICreatePlayerFunction,
  ISetupPlayerFunction,
  IOnPlayerCreatedFunction,
  IOnPlayerLoadedFunction,
  IOnPlayerLoadErrorFunction,
  IOnPlayerReadyFunction,
  IOnPlayerSetupFunction,
  IOnPlayerSetupErrorFunction,
} from 'byteark-player-react'
```

## Player Instance Access

Use `onReady` callback with `useRef` to store the player instance:

```tsx
import { useRef } from 'react'
import { ByteArkPlayerContainer } from 'byteark-player-react'
import type { ByteArkPlayer } from 'byteark-player-react'

function VideoPlayer() {
  const playerRef = useRef<ByteArkPlayer | null>(null)

  const handleReady = (player: ByteArkPlayer) => {
    playerRef.current = player
  }

  const handleSeekTo = (time: number) => {
    playerRef.current?.currentTime(time)
  }

  return (
    <ByteArkPlayerContainer
      fluid
      aspectRatio="16:9"
      sources={[{ src: '...', type: 'application/x-mpegURL' }]}
      onReady={handleReady}
    />
  )
}
```

## Event Handling

Use `onReady` to subscribe to player events. Clean up with `useEffect`:

```tsx
import { useRef, useEffect } from 'react'
import { ByteArkPlayerContainer } from 'byteark-player-react'
import type { ByteArkPlayer } from 'byteark-player-react'

function VideoPlayer() {
  const playerRef = useRef<ByteArkPlayer | null>(null)

  useEffect(() => {
    return () => {
      // Player is automatically disposed when component unmounts
      playerRef.current = null
    }
  }, [])

  const handleReady = (player: ByteArkPlayer) => {
    playerRef.current = player

    player.on('play', () => console.log('Playing'))
    player.on('pause', () => console.log('Paused'))
    player.on('ended', () => console.log('Ended'))
    player.on('error', () => console.error('Error:', player.error()))
  }

  return (
    <ByteArkPlayerContainer
      fluid
      aspectRatio="16:9"
      sources={[{ src: '...', type: 'application/x-mpegURL' }]}
      onReady={handleReady}
    />
  )
}
```

## Lazy Loading

Load player resources only when the user clicks the placeholder:

```tsx
<ByteArkPlayerContainer
  lazyload
  poster="https://example.com/poster.jpg"
  sources={[{ src: '...', type: 'application/x-mpegURL' }]}
/>
```

## Custom Placeholder

```tsx
import type { ICreatePlaceholderFunction } from 'byteark-player-react'

const createPlaceholder: ICreatePlaceholderFunction = (props) => {
  return (
    <div
      style={{ position: 'relative', cursor: 'pointer' }}
      onClick={props.onClick}
    >
      <img src={props.poster} alt="Video poster" style={{ width: '100%' }} />
      <button style={{ position: 'absolute', top: '50%', left: '50%' }}>
        Play
      </button>
    </div>
  )
}

<ByteArkPlayerContainer
  lazyload
  createPlaceholderFunction={createPlaceholder}
  sources={[{ src: '...', type: 'application/x-mpegURL' }]}
/>
```

## Custom XHR (Auth Headers)

```tsx
<ByteArkPlayerContainer
  fluid
  aspectRatio="16:9"
  sources={[{ src: '...', type: 'application/x-mpegURL' }]}
  html5={{
    hlsjs: {
      xhrSetup: (xhr: XMLHttpRequest, url: string) => {
        xhr.withCredentials = true
      }
    }
  }}
/>
```

## Next.js SSR

ByteArk Player requires browser APIs and must be loaded client-side only.

### App Router (Next.js 13+)

**Step 1:** Create a client-only wrapper:

```tsx
// components/byteark-player.tsx
'use client'

import { ByteArkPlayerContainer } from 'byteark-player-react'
export default ByteArkPlayerContainer
```

**Step 2:** Dynamic import in your page or component:

```tsx
// app/page.tsx
'use client'

import dynamic from 'next/dynamic'
import type { ByteArkPlayerContainerProps } from 'byteark-player-react'

const ByteArkPlayerContainer = dynamic(
  () => import('@/components/byteark-player'),
  {
    ssr: false,
    loading: () => (
      <div className="flex aspect-video w-full items-center justify-center bg-black">
        <span className="text-white">Loading player...</span>
      </div>
    ),
  }
)

export default function Page() {
  return (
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
  )
}
```

### Pages Router

```tsx
// pages/video.tsx
import dynamic from 'next/dynamic'

const ByteArkPlayerContainer = dynamic(
  () => import('byteark-player-react').then((mod) => mod.ByteArkPlayerContainer),
  { ssr: false }
)

export default function VideoPage() {
  return (
    <ByteArkPlayerContainer
      fluid
      aspectRatio="16:9"
      sources={[{ src: '...', type: 'application/x-mpegURL' }]}
    />
  )
}
```

## DRM Support Check

```tsx
import { isBrowserSupportDrm } from 'byteark-player-react'

async function checkDrm() {
  try {
    const support = await isBrowserSupportDrm()
    console.log('Widevine:', support.widevine)
    console.log('FairPlay:', support.fairplay)
  } catch {
    console.log('DRM not supported')
  }
}
```

## Complete Example

```tsx
'use client'

import { useRef, useCallback } from 'react'
import { ByteArkPlayerContainer } from 'byteark-player-react'
import type {
  ByteArkPlayer,
  ByteArkPlayerContainerProps,
} from 'byteark-player-react'

const playerOptions: ByteArkPlayerContainerProps = {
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
    videoId: 'TZyZheqEJUwC',
    poster: 'https://stream-image.byteark.com/image/video-cover-480p/7/H/7H6hEZrLH.png',
  }],
  plugins: {
    bytearkLighthouse: {
      projectId: 'my-project',
    },
    bytearkStoryboard: {
      autoDiscoverStoryboard: true,
    },
  },
}

export default function VideoPlayer() {
  const playerRef = useRef<ByteArkPlayer | null>(null)

  const handleReady = useCallback((player: ByteArkPlayer) => {
    playerRef.current = player

    player.on('firstplay', () => {
      console.log('First play')
    })

    player.on('error', () => {
      const error = player.error()
      console.error('Player error:', error)
    })
  }, [])

  const handleLoadError = useCallback(
    (error: Error) => {
      console.error('Failed to load player:', error)
    },
    []
  )

  return (
    <ByteArkPlayerContainer
      {...playerOptions}
      onReady={handleReady}
      onPlayerLoadError={handleLoadError}
    />
  )
}
```

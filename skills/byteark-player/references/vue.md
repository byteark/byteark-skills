# Vue

## Table of Contents

- [Installation](#installation)
- [Basic Usage](#basic-usage)
- [Props](#props)
- [Events](#events)
- [TypeScript Types](#typescript-types)
- [Player Instance Access](#player-instance-access)
- [Lazy Loading](#lazy-loading)
- [Custom XHR (Auth Headers)](#custom-xhr-auth-headers)
- [Nuxt.js SSR](#nuxtjs-ssr)
- [DRM Support Check](#drm-support-check)
- [Complete Example](#complete-example)

## Installation

```bash
npm install @byteark/byteark-player-vue
# or
pnpm add @byteark/byteark-player-vue
```

**Version compatibility:**

| Vue | Package Version |
|-----|-----------------|
| 3.x | 4.x (latest) |
| 2.x | 3.x |

Import CSS in your entry file or component:

```typescript
import '@byteark/byteark-player-vue/dist/@byteark/byteark-player-vue.css'
```

## Basic Usage

```vue
<template>
  <ByteArkPlayerContainer :options="playerOptions" />
</template>

<script setup lang="ts">
import ByteArkPlayerContainer from '@byteark/byteark-player-vue'
import '@byteark/byteark-player-vue/dist/@byteark/byteark-player-vue.css'
import type { ByteArkPlayerOptions } from '@byteark/byteark-player-vue'

const playerOptions: ByteArkPlayerOptions = {
  autoplay: 'any',
  fluid: true,
  aspectRatio: '16:9',
  poster: 'https://example.com/poster.jpg',
  sources: [{
    src: 'https://example.com/video.m3u8',
    type: 'application/x-mpegURL',
    title: 'My Video',
    videoId: 'video-123',
  }],
}
</script>
```

## Props

| Prop | Type | Description |
|------|------|-------------|
| `options` | `ByteArkPlayerOptions` | Player options object (required) |
| `customClass` | `string` | Custom CSS class |
| `lazyload` | `boolean` | Load player on click |
| `playerSlugId` | `string` | ByteArk managed player slug ID |
| `playerVersion` | `string` | Player core version (default `'v2'`) |
| `playerEndpoint` | `string` | Custom player CDN endpoint |
| `playerServerEndpoint` | `string` | Custom player server endpoint |
| `playerJsFileName` | `string` | Custom player JS filename |
| `playerCssFileName` | `string` | Custom player CSS filename |
| `createPlayerFunction` | `ICreatePlayerFunction` | Custom player factory |
| `setupPlayerFunction` | `ISetupPlayerFunction` | Custom setup function |

### Callback Props

These can also be passed as props instead of events:

| Prop | Parameters | Description |
|------|------------|-------------|
| `onPlayerLoaded` | `()` | Resources loaded |
| `onPlayerLoadError` | `(error, originalError)` | Load failed |
| `onPlayerSetup` | `()` | Setup complete |
| `onPlayerSetupError` | `(error, originalError)` | Setup failed |
| `onPlayerCreated` | `(player: ByteArkPlayer)` | Instance created |
| `onPlayerReady` | `(player: ByteArkPlayer)` | Ready for playback |

## Events

The Vue component emits events for both lifecycle and playback state changes.

### Lifecycle Events

| Event | Parameters | Description |
|-------|------------|-------------|
| `@loaded` | `()` | Player resources loaded |
| `@loaderror` | `(error, originalError)` | Failed to load resources |
| `@setup` | `()` | Player setup complete |
| `@setuperror` | `(error, originalError)` | Setup failed |
| `@created` | `(player: ByteArkPlayer)` | Player instance created |
| `@ready` | `(player: ByteArkPlayer)` | Player ready |

### Playback Events

| Event | Parameters | Description |
|-------|------------|-------------|
| `@firstplay` | `(player: ByteArkPlayer)` | First playback started |
| `@play` | `(player, currentTime: number)` | Playing |
| `@pause` | `(player, currentTime: number)` | Paused |
| `@ended` | `(player)` | Playback ended |
| `@timeupdate` | `(player, currentTime: number)` | Time changed |
| `@seeking` | `(player, currentTime: number)` | Seeking |
| `@seeked` | `(player, currentTime: number)` | Seek completed |
| `@waiting` | `(player)` | Waiting for data |
| `@stalled` | `(player)` | Data transfer stalled |
| `@fullscreenchange` | `(player, isFullscreen: boolean)` | Fullscreen toggled |
| `@volumechange` | `(player, volume: number)` | Volume changed |
| `@ratechange` | `(player, playbackSpeed: number)` | Playback speed changed |
| `@enterpictureinpicture` | `(player)` | Entered PiP |
| `@leavepictureinpicture` | `(player)` | Left PiP |
| `@error` | `(player, error)` | Playback error |

## TypeScript Types

```typescript
import ByteArkPlayerContainer from '@byteark/byteark-player-vue'
import { isBrowserSupportDrm } from '@byteark/byteark-player-vue'

import type {
  ByteArkPlayer,
  ByteArkPlayerOptions,
  ByteArkPlayerSource,
  ByteArkPlayerError,
  ByteArkPlayerPlugins,
  ByteArkPlayerContainerProps,
  ByteArkPlayerInfo,
  ByteArkPlayerQualityLevelItem,
  ByteArkAdsPluginOptions,
  ByteArkLighthousePluginOptions,
  ByteArkLighthouseSourceMetadata,
  ByteArkVolumeBoosterPluginOptions,
  ByteArkRetentionChartPluginOptions,
  ByteArkStoryboardPluginOptions,
  ICreatePlayerFunction,
  ISetupPlayerFunction,
} from '@byteark/byteark-player-vue'
```

## Player Instance Access

Capture the player instance via the `@ready` event:

```vue
<template>
  <ByteArkPlayerContainer :options="playerOptions" @ready="onReady" />
  <button @click="togglePlay">Toggle Play</button>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import ByteArkPlayerContainer from '@byteark/byteark-player-vue'
import type { ByteArkPlayer, ByteArkPlayerOptions } from '@byteark/byteark-player-vue'

const player = ref<ByteArkPlayer | null>(null)

const playerOptions: ByteArkPlayerOptions = {
  fluid: true,
  aspectRatio: '16:9',
  sources: [{ src: '...', type: 'application/x-mpegURL' }],
}

const onReady = (p: ByteArkPlayer) => {
  player.value = p
}

const togglePlay = () => {
  if (player.value?.paused()) {
    player.value.play()
  } else {
    player.value?.pause()
  }
}
</script>
```

## Lazy Loading

```vue
<ByteArkPlayerContainer
  :options="playerOptions"
  :lazyload="true"
/>
```

## Custom XHR (Auth Headers)

```vue
<script setup lang="ts">
const playerOptions: ByteArkPlayerOptions = {
  fluid: true,
  aspectRatio: '16:9',
  sources: [{ src: '...', type: 'application/x-mpegURL' }],
  html5: {
    hlsjs: {
      xhrSetup: (xhr: XMLHttpRequest, url: string) => {
        xhr.withCredentials = true
      },
    },
  },
}
</script>
```

## Nuxt.js SSR

ByteArk Player requires browser APIs. Use `<ClientOnly>` to prevent server-side rendering.

### Nuxt 3

```vue
<!-- pages/video.vue -->
<template>
  <ClientOnly>
    <ByteArkPlayerContainer :options="playerOptions" @ready="onReady" />
    <template #fallback>
      <div class="aspect-video bg-black flex items-center justify-center">
        <span class="text-white">Loading player...</span>
      </div>
    </template>
  </ClientOnly>
</template>

<script setup lang="ts">
import ByteArkPlayerContainer from '@byteark/byteark-player-vue'
import '@byteark/byteark-player-vue/dist/@byteark/byteark-player-vue.css'
import type { ByteArkPlayer, ByteArkPlayerOptions } from '@byteark/byteark-player-vue'

const playerOptions: ByteArkPlayerOptions = {
  autoplay: 'any',
  fluid: true,
  aspectRatio: '16:9',
  sources: [{
    src: 'https://example.com/video.m3u8',
    type: 'application/x-mpegURL',
    title: 'My Video',
    videoId: 'video-123',
  }],
}

const onReady = (player: ByteArkPlayer) => {
  console.log('Player ready:', player.info())
}
</script>
```

### Alternative: `.client.vue` Convention

Create the component as `ByteArkPlayer.client.vue` so Nuxt auto-excludes it from SSR:

```vue
<!-- components/ByteArkPlayer.client.vue -->
<template>
  <ByteArkPlayerContainer :options="options" v-bind="$attrs" />
</template>

<script setup lang="ts">
import ByteArkPlayerContainer from '@byteark/byteark-player-vue'
import '@byteark/byteark-player-vue/dist/@byteark/byteark-player-vue.css'
import type { ByteArkPlayerOptions } from '@byteark/byteark-player-vue'

defineProps<{ options: ByteArkPlayerOptions }>()
</script>
```

## DRM Support Check

```typescript
import { isBrowserSupportDrm } from '@byteark/byteark-player-vue'

const drmSupport = await isBrowserSupportDrm()
// { widevine: boolean, fairplay: boolean }
```

## Complete Example

```vue
<template>
  <div>
    <ByteArkPlayerContainer
      :options="playerOptions"
      @ready="onReady"
      @firstplay="onFirstPlay"
      @play="onPlay"
      @pause="onPause"
      @ended="onEnded"
      @timeupdate="onTimeUpdate"
      @error="onError"
    />
    <div>
      <p>Current time: {{ currentTime.toFixed(1) }}s</p>
      <button @click="seekTo(0)">Restart</button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import ByteArkPlayerContainer from '@byteark/byteark-player-vue'
import '@byteark/byteark-player-vue/dist/@byteark/byteark-player-vue.css'
import type { ByteArkPlayer, ByteArkPlayerOptions } from '@byteark/byteark-player-vue'

const player = ref<ByteArkPlayer | null>(null)
const currentTime = ref(0)

const playerOptions: ByteArkPlayerOptions = {
  autoplay: 'any',
  fluid: true,
  aspectRatio: '16:9',
  controls: true,
  seekButtons: true,
  playbackRates: [0.5, 1, 1.5, 2],
  poster: 'https://stream-image.byteark.com/image/video-cover-480p/7/K/7KPloVWgN.png',
  sources: [{
    src: 'https://byteark-playertzxedwv.stream-playlist.byteark.com/streams/TZyZheqEJUwC/playlist.m3u8',
    type: 'application/x-mpegURL',
    title: 'Big Buck Bunny',
    videoId: 'TZyZheqEJUwC',
    poster: 'https://stream-image.byteark.com/image/video-cover-480p/7/K/7KPloVWgN.png',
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

const onReady = (p: ByteArkPlayer) => {
  player.value = p
}

const onFirstPlay = () => console.log('First play')
const onPlay = (_p: ByteArkPlayer, time: number) => console.log('Play at', time)
const onPause = (_p: ByteArkPlayer, time: number) => console.log('Pause at', time)
const onEnded = () => console.log('Ended')
const onTimeUpdate = (_p: ByteArkPlayer, time: number) => { currentTime.value = time }
const onError = (_p: ByteArkPlayer, error: unknown) => console.error('Error:', error)

const seekTo = (time: number) => {
  player.value?.currentTime(time)
}
</script>
```

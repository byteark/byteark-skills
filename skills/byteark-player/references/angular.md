# Angular

## Table of Contents

- [Installation](#installation)
- [Basic Usage](#basic-usage)
- [Component Inputs](#component-inputs)
- [Callback Props](#callback-props)
- [TypeScript Types](#typescript-types)
- [Player Instance Access](#player-instance-access)
- [Custom Placeholder](#custom-placeholder)
- [Custom XHR (Auth Headers)](#custom-xhr-auth-headers)
- [Angular SSR](#angular-ssr)
- [DRM Support Check](#drm-support-check)
- [Complete Example](#complete-example)

## Installation

```bash
npm install @byteark/byteark-player-angular
# or
pnpm add @byteark/byteark-player-angular
```

Requires Angular 19+. Peer dependencies: `@angular/common`, `@angular/core`, `@types/video.js`

## Basic Usage

```typescript
import { Component } from '@angular/core'
import {
  ByteArkPlayerContainer,
  type ByteArkPlayerContainerProps,
} from '@byteark/byteark-player-angular'

@Component({
  selector: 'app-video-player',
  standalone: true,
  imports: [ByteArkPlayerContainer],
  template: `
    <byteark-player-container [options]="options" />
  `,
})
export class VideoPlayerComponent {
  options: ByteArkPlayerContainerProps = {
    fluid: true,
    autoplay: 'any',
    aspectRatio: '16:9',
    poster: 'https://example.com/poster.jpg',
    sources: [{
      src: 'https://example.com/video.m3u8',
      type: 'application/x-mpegURL',
      title: 'My Video',
      videoId: 'video-123',
    }],
  }
}
```

## Component Inputs

The `<byteark-player-container>` is a standalone component with the following inputs:

| Input | Type | Default | Description |
|-------|------|---------|-------------|
| `[options]` | `ByteArkPlayerContainerProps` | required | All player options |
| `[playerEndpoint]` | `string` | CDN default | Custom player CDN endpoint |
| `[playerServerEndpoint]` | `string` | Server default | Custom player server endpoint |
| `[playerVersion]` | `string` | `'v2'` | Player core version |
| `[playerJsFileName]` | `string` | `'byteark-player.min.js'` | Custom JS filename |
| `[playerCssFileName]` | `string` | `'byteark-player.min.css'` | Custom CSS filename |
| `[createPlayerFunction]` | `CreatePlayerFunction` | default | Custom player factory |
| `[setupPlayerFunction]` | `SetupPlayerFunction` | default | Custom setup function |

### Angular-Specific Options

These are included in the `ByteArkPlayerContainerProps` object:

| Property | Type | Description |
|----------|------|-------------|
| `class` | `string` | Custom CSS class on container |
| `placeholderTemplate` | `TemplateRef<unknown>` | Custom Angular placeholder template |

## Callback Props

Callbacks are passed inside the `options` object:

| Property | Parameters | Description |
|----------|------------|-------------|
| `onPlayerLoaded` | `()` | Resources loaded |
| `onPlayerLoadError` | `(error, originalError)` | Load failed |
| `onPlayerSetup` | `()` | Setup complete |
| `onPlayerSetupError` | `(error, originalError)` | Setup failed |
| `onPlayerCreated` | `(player: ByteArkPlayer)` | Instance created |
| `onReady` | `(player: ByteArkPlayer)` | Player ready |

## TypeScript Types

```typescript
import {
  ByteArkPlayerContainer,
  isBrowserSupportDrm,
} from '@byteark/byteark-player-angular'

import type {
  ByteArkPlayer,
  ByteArkPlayerContainerProps,
  ByteArkPlayerSource,
  ByteArkPlayerError,
  ByteArkPlayerOptions,
  ByteArkPlayerPlugins,
  ByteArkPlayerInfo,
  ByteArkPlayerQualityLevelItem,
  ByteArkAdsPluginOptions,
  ByteArkLighthousePluginOptions,
  ByteArkStoryboardPluginOptions,
  ByteArkVolumeBoosterPluginOptions,
  ByteArkRetentionChartPluginOptions,
} from '@byteark/byteark-player-angular'
```

## Player Instance Access

Use the `onReady` callback in options to capture the player instance:

```typescript
import { Component } from '@angular/core'
import {
  ByteArkPlayerContainer,
  type ByteArkPlayerContainerProps,
  type ByteArkPlayer,
} from '@byteark/byteark-player-angular'

@Component({
  selector: 'app-video-player',
  standalone: true,
  imports: [ByteArkPlayerContainer],
  template: `
    <byteark-player-container [options]="options" />
    <button (click)="togglePlay()">Toggle Play</button>
  `,
})
export class VideoPlayerComponent {
  private player: ByteArkPlayer | null = null

  options: ByteArkPlayerContainerProps = {
    fluid: true,
    aspectRatio: '16:9',
    sources: [{ src: '...', type: 'application/x-mpegURL' }],
    onReady: (player: ByteArkPlayer) => {
      this.player = player
    },
  }

  togglePlay() {
    if (this.player?.paused()) {
      this.player.play()
    } else {
      this.player?.pause()
    }
  }
}
```

## Custom Placeholder

Use `TemplateRef` for a custom placeholder with lazy loading:

```typescript
import { Component, ViewChild, TemplateRef, type AfterViewInit } from '@angular/core'
import {
  ByteArkPlayerContainer,
  type ByteArkPlayerContainerProps,
} from '@byteark/byteark-player-angular'

@Component({
  selector: 'app-video-player',
  standalone: true,
  imports: [ByteArkPlayerContainer],
  template: `
    <ng-template #placeholder>
      <div class="custom-placeholder">
        <img [src]="posterUrl" alt="Video poster" />
        <button>Play Video</button>
      </div>
    </ng-template>

    <byteark-player-container [options]="options" />
  `,
})
export class VideoPlayerComponent implements AfterViewInit {
  @ViewChild('placeholder', { static: true })
  placeholderTemplate!: TemplateRef<unknown>

  posterUrl = 'https://example.com/poster.jpg'

  options: ByteArkPlayerContainerProps = {
    fluid: true,
    aspectRatio: '16:9',
    sources: [{ src: '...', type: 'application/x-mpegURL' }],
  }

  ngAfterViewInit() {
    this.options = {
      ...this.options,
      placeholderTemplate: this.placeholderTemplate,
    }
  }
}
```

## Custom XHR (Auth Headers)

```typescript
options: ByteArkPlayerContainerProps = {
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
```

## Angular SSR

The `ByteArkPlayerContainer` component uses `isPlatformBrowser()` internally to detect SSR. Player initialization is automatically skipped on the server -- no additional configuration needed.

## DRM Support Check

```typescript
import { isBrowserSupportDrm } from '@byteark/byteark-player-angular'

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

```typescript
import { Component } from '@angular/core'
import {
  ByteArkPlayerContainer,
  type ByteArkPlayerContainerProps,
  type ByteArkPlayer,
} from '@byteark/byteark-player-angular'

@Component({
  selector: 'app-video-player',
  standalone: true,
  imports: [ByteArkPlayerContainer],
  template: `
    <byteark-player-container [options]="options" />
    <div>
      <p>Current time: {{ currentTime.toFixed(1) }}s</p>
      <button (click)="seekTo(0)">Restart</button>
      <button (click)="togglePlay()">{{ isPlaying ? 'Pause' : 'Play' }}</button>
    </div>
  `,
})
export class VideoPlayerComponent {
  private player: ByteArkPlayer | null = null
  currentTime = 0
  isPlaying = false

  options: ByteArkPlayerContainerProps = {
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
    }],
    plugins: {
      bytearkLighthouse: {
        projectId: 'my-project',
      },
      bytearkStoryboard: {
        autoDiscoverStoryboard: true,
      },
    },
    onReady: (player: ByteArkPlayer) => {
      this.player = player

      player.on('timeupdate', () => {
        this.currentTime = player.currentTime()
      })

      player.on('play', () => { this.isPlaying = true })
      player.on('pause', () => { this.isPlaying = false })
      player.on('ended', () => { this.isPlaying = false })

      player.on('error', () => {
        console.error('Player error:', player.error())
      })
    },
    onPlayerLoadError: (error) => {
      console.error('Failed to load player:', error)
    },
  }

  togglePlay() {
    if (this.player?.paused()) {
      this.player.play()
    } else {
      this.player?.pause()
    }
  }

  seekTo(time: number) {
    this.player?.currentTime(time)
  }
}
```

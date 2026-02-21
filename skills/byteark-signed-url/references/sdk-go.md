# Go SDK — byteark-sdk-go

## Install

```bash
go get github.com/byteark/byteark-sdk-go
```

## Import

```go
import bytearksigner "github.com/byteark/byteark-sdk-go"
```

## Setup

The Go SDK uses a **singleton pattern**. Call `CreateSigner` once at startup to configure the global signer:

```go
err := bytearksigner.CreateSigner(bytearksigner.SignerOptions{
    AccessID:     "your-access-id",
    AccessSecret: "your-access-secret",
    DefaultAge:   900, // optional, seconds (default: 900)
})
if err != nil {
    panic(err)
}
```

After setup, use the package-level `Sign` and `Verify` functions, or access the singleton directly via `CurrentSigner()`.

**Alternative:** Use the `Signer` struct directly for non-singleton usage:

```go
signer := bytearksigner.CurrentSigner()
signer.SetAccessID("your-access-id")
signer.SetAccessSecret("your-access-secret")
signer.SetDefaultAge(3600)
```

## SignOptions

`SignOptions` is `map[string]string`. Keys are the same as other SDKs: `method`, `path_prefix`, `client_ip`, `user_agent`, `geo_allow`, `geo_block`.

## Sign(url, expires, options)

Returns `(string, error)`. Pass `expires: 0` to use `current_time + default_age`.

### Basic Signing

```go
signedUrl, err := bytearksigner.Sign(
    "https://cdn.example.com/videos/movie.mp4",
    0,
    bytearksigner.SignOptions{},
)
```

### With Custom Expiration

```go
signedUrl, err := bytearksigner.Sign(
    "https://cdn.example.com/videos/movie.mp4",
    1700000000,
    bytearksigner.SignOptions{},
)
```

### With Path Prefix (HLS)

```go
signedUrl, err := bytearksigner.Sign(
    "https://cdn.example.com/live/stream01/playlist.m3u8",
    0,
    bytearksigner.SignOptions{
        "path_prefix": "/live/stream01/",
    },
)
```

### With Client IP Restriction

```go
signedUrl, err := bytearksigner.Sign(
    "https://cdn.example.com/videos/movie.mp4",
    0,
    bytearksigner.SignOptions{
        "client_ip": "203.0.113.50",
    },
)
```

### With Geo Restriction

```go
signedUrl, err := bytearksigner.Sign(
    "https://cdn.example.com/live/stream/playlist.m3u8",
    0,
    bytearksigner.SignOptions{
        "path_prefix": "/live/stream/",
        "geo_allow":   "TH,SG",
    },
)
```

### With User-Agent Binding

```go
signedUrl, err := bytearksigner.Sign(
    "https://cdn.example.com/videos/movie.mp4",
    0,
    bytearksigner.SignOptions{
        "user_agent": r.Header.Get("User-Agent"),
    },
)
```

## Verify(url, now)

Returns `(bool, error)`. Pass `now: 0` to use current time.

```go
isValid, err := bytearksigner.Verify(
    "https://cdn.example.com/videos/movie.mp4?x_ark_access_id=...&x_ark_signature=...",
    0,
)
```

**Note:** Like the JS SDK, verify() rebuilds options from query params. It cannot verify `client_ip` or `user_agent` restricted URLs because the actual values are masked in the URL.

## HTTP Handler Example

```go
package main

import (
    "encoding/json"
    "log"
    "net/http"
    "os"

    bytearksigner "github.com/byteark/byteark-sdk-go"
)

func main() {
    err := bytearksigner.CreateSigner(bytearksigner.SignerOptions{
        AccessID:     os.Getenv("BYTEARK_ACCESS_ID"),
        AccessSecret: os.Getenv("BYTEARK_ACCESS_SECRET"),
        DefaultAge:   3600,
    })
    if err != nil {
        log.Fatal(err)
    }

    http.HandleFunc("/api/video/{id}/url", handleVideoURL)
    log.Fatal(http.ListenAndServe(":8080", nil))
}

func handleVideoURL(w http.ResponseWriter, r *http.Request) {
    videoID := r.PathValue("id")
    videoURL := "https://cdn.example.com/videos/" + videoID + "/playlist.m3u8"

    signedURL, err := bytearksigner.Sign(videoURL, 0, bytearksigner.SignOptions{
        "path_prefix": "/videos/" + videoID + "/",
        "client_ip":   r.RemoteAddr,
    })
    if err != nil {
        http.Error(w, "signing failed", http.StatusInternalServerError)
        return
    }

    json.NewEncoder(w).Encode(map[string]string{"url": signedURL})
}
```

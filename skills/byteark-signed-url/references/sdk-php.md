# PHP SDK — byteark/byteark-sdk-php

## Install

```bash
composer require byteark/byteark-sdk-php
```

## Create Signer

```php
use ByteArk\Signer\ByteArkV2UrlSigner;

$signer = new ByteArkV2UrlSigner([
    'access_id' => 'your-access-id',
    'access_secret' => 'your-access-secret',
    'default_age' => 900, // optional, seconds (default: 900)
]);
```

## sign($url, $expires = null, $options = [])

Returns a signed URL string. The input URL must **not** contain query parameters.

**Parameters:**
- `$url` (string) — the URL to sign (no query string allowed)
- `$expires` (int | null) — Unix timestamp; if `null`, uses `time() + default_age`
- `$options` (array) — signing options

### Basic Signing

```php
$signedUrl = $signer->sign('https://cdn.example.com/videos/movie.mp4');
```

### With Custom Expiration

```php
$signedUrl = $signer->sign(
    'https://cdn.example.com/videos/movie.mp4',
    1700000000
);
```

### With Path Prefix (HLS)

```php
$signedUrl = $signer->sign(
    'https://cdn.example.com/live/stream01/playlist.m3u8',
    null,
    ['path_prefix' => '/live/stream01/']
);
```

### With Client IP Restriction

```php
$signedUrl = $signer->sign(
    'https://cdn.example.com/videos/movie.mp4',
    null,
    ['client_ip' => '203.0.113.50']
);
```

### With Geo Restriction

```php
$signedUrl = $signer->sign(
    'https://cdn.example.com/live/stream/playlist.m3u8',
    null,
    [
        'path_prefix' => '/live/stream/',
        'geo_allow' => 'TH,SG',
    ]
);
```

### With User-Agent Binding

```php
$signedUrl = $signer->sign(
    'https://cdn.example.com/videos/movie.mp4',
    null,
    ['user_agent' => $_SERVER['HTTP_USER_AGENT']]
);
```

## RequestInfo Helper

The PHP SDK provides a `RequestInfo` class to extract client info from `$_SERVER`:

```php
use ByteArk\Request\RequestInfo;

$requestInfo = new RequestInfo($_SERVER);

$signedUrl = $signer->sign(
    'https://cdn.example.com/videos/movie.mp4',
    null,
    [
        'client_ip' => $requestInfo->get('client_ip'),
        'user_agent' => $requestInfo->get('user_agent'),
    ]
);
```

Available keys for `get()`:
- `'client_ip'` — returns `REMOTE_ADDR`
- `'user_agent'` — returns `HTTP_USER_AGENT`

`getCurrentUrl()` returns the current request URL from `$_SERVER`.

## Verification

The PHP SDK does not include a built-in `verify()` method. To verify signed URLs in PHP, implement the algorithm from [algorithm.md](algorithm.md) — parse the query parameters, check expiration, and recompute the signature.

## Laravel Example

```php
use ByteArk\Signer\ByteArkV2UrlSigner;

class VideoController extends Controller
{
    private ByteArkV2UrlSigner $signer;

    public function __construct()
    {
        $this->signer = new ByteArkV2UrlSigner([
            'access_id' => config('byteark.access_id'),
            'access_secret' => config('byteark.access_secret'),
            'default_age' => 3600,
        ]);
    }

    public function getSignedUrl(Request $request, string $videoId)
    {
        $videoUrl = "https://cdn.example.com/videos/{$videoId}/playlist.m3u8";
        $signedUrl = $this->signer->sign($videoUrl, null, [
            'path_prefix' => "/videos/{$videoId}/",
            'client_ip' => $request->ip(),
        ]);

        return response()->json(['url' => $signedUrl]);
    }
}
```

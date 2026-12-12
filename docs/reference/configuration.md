---
lang: en-US
title: Configuration
description: Configuration options for VideoCMS
---

# Configuration

## Startup environment variables

Set these case-sensitive names in the VideoCMS process environment, or under the `videocms` service's `environment` or `env_file` in Docker Compose. Recreate the service after changing its Compose environment with `docker compose up -d videocms`. Relative paths are resolved from the VideoCMS working directory, which is `/app` in the packaged image.

| Variable | Description | Default |
| --- | --- | --- |
| `Host` | HTTP listen address and port. | `:3000` |
| `FolderVideoQualitysPriv` | Local mount path for authoritative sources and processed media. | `./videos/qualitys` |
| `FolderVideoQualitysPub` | URL path prefix for player media endpoints. | `/videos/qualitys` |
| `FolderVideoUploadsPriv` | Local staging path for uploads and prepared downloads. | `./videos/uploads` |
| `StorageScratchDir` | Temporary workspace for tools processing remote media. | `./videos/scratch` |
| `StorageEncryptionKey` | Base64-encoded 32-byte key for remote storage credentials. Generate it with `openssl rand -base64 32` and preserve it with your backups. Required when saving remote mounts. | Unset |
| `StatsDriveName` | Device name used for disk statistics. | `nvme0n1` |

Configure remote storage mounts and pools in **Administration → Storage**. A local-only installation can use the defaults above. See [Storage Pools](../operations/storage.md) for setup and recovery.

## Database-backed settings

Edit these values in **Config** in the administrator dashboard. VideoCMS stores them in SQLite. The defaults below apply to new installations. Restart the server when the UI indicates a setting requires it. The public `/api/config` response includes only settings used by the client.

### General Settings

| Variable | Description | Default |
| :--- | :--- | :--- |
| `AppName` | The name of your application instance. | `VideoCMS` |
| `BaseUrl` | The public URL users open, including its scheme, such as `https://video.example.com`. | `http://127.0.0.1:3000` |
| `ProjectExampleVideo` | UUID of an example video. | `notfound` |

### Security & Authentication

| Variable | Description | Default |
| :--- | :--- | :--- |
| `JwtSecretKey` | Server-managed session signing key. Rotate through **Config → Security → Rotate signing keys**. | Generated |
| `JwtMediaSecretKey` | Server-managed media signing key. Rotating both keys takes effect immediately and resets sessions and playback cookies. | Generated |
| `TrustedProxies` | Comma-separated trusted proxy CIDR ranges. Use `/32` for one IPv4 address or `/128` for one IPv6 address. | Unset |
| `TrustLocalTraffic` | Trust forwarded headers from loopback, link-local, and private peers. | `false` |
| `CorsAllowOrigins` | Comma-separated origins for cross-origin API clients. | `*` |
| `CorsAllowHeaders` | Allowed CORS headers. | `*` |
| `CorsAllowCredentials` | Allow CORS credentials (true/false). | `true` |

### Feature Flags

| Variable | Description | Default |
| :--- | :--- | :--- |
| `EncodingEnabled` | Enable video encoding (true/false). | `true` |
| `UploadEnabled` | Enable video uploads (true/false). | `true` |
| `DownloadEnabled` | Enable prepared video downloads. Disabling cancels queued/active preparations and removes ready artifacts. | `true` |
| `RemoteDownloadEnabled` | Enable server-side remote downloads (true/false). Disabling cancels pending/running remote jobs. | `true` |
| `PlayerV2Enabled` | Enable the V2 player (true/false). | `true` |
| `ContinueWatchingPopupEnabled` | Enable "Continue Watching" popup (true/false). | `true` |
| `ReloadHtml` | Enable HTML reloading (dev mode) (true/false). | `false` |

### Limits & Performance

| Variable | Description | Default |
| :--- | :--- | :--- |
| `RatelimitEnabled` | Enable rate limiting (true/false). | `false` |
| `RatelimitRateGlobal` | Global rate limit rate. | `100` |
| `RatelimitBurstGlobal` | Global rate limit burst. | `200` |
| `RatelimitRateAuth` | Auth rate limit rate. | `5` |
| `RatelimitBurstAuth` | Auth rate limit burst. | `10` |
| `RatelimitRateApi` | API rate limit rate. | `50` |
| `RatelimitBurstApi` | API rate limit burst. | `100` |
| `RatelimitRateUpload` | Upload rate limit rate. | `20` |
| `RatelimitBurstUpload` | Upload rate limit burst. | `50` |
| `RatelimitRateWeb` | Web rate limit rate. | `50` |
| `RatelimitBurstWeb` | Web rate limit burst. | `100` |
| `MaxItemsMultiDelete` | Max items for bulk deletion. | `1000` |
| `MaxRunningEncodes` | Max concurrent encoding jobs. | `1` |
| `MaxParallelFFmpegTasks` | Shared capacity for encoding, thumbnails, and prepared downloads (1-16). Existing installations initially inherit the larger of their encode and download-preparation limits. | `1` for new installations |
| `MaxParallelDownloads` | Max concurrent remote download jobs. | `1` |
| `RemoteDownloadTimeout` | Max seconds for one remote download. | `3600` |
| `MaxParallelDownloadPreparations` | Max concurrent FFmpeg packaging jobs for public downloads (1-8). | `1` |
| `MaxQueuedDownloadPreparations` | Max public download preparation jobs waiting for a worker (1-500). | `20` |
| `DownloadPreparationRetentionHours` | Hours newly prepared files remain available (1-168). | `6` |
| `MaxFramerate` | Max framerate for encoded videos. | `60` |
| `MaxUploadFilesize` | Max upload file size (bytes). | `5,368,709,120` (5 GiB) |
| `MaxUploadChunkSize` | Max tus PATCH request body size (bytes). Keep this below reverse-proxy upload body limits. | `20,971,520` (20 MiB) |
| `MaxUploadSessions` | Max active upload sessions. | `10` |
| `MaxPostSize` | General HTTP request body limit in bytes. Also applies to v2 simple uploads. Legacy simple uploads and tus use their route-specific body limits. | `104,857,600` (100 MiB) |

### CDN Integration

| Variable | Description | Default |
| :--- | :--- | :--- |
| `CloudflareEnabled` | Enable Cloudflare integration (true/false). | `false` |
| `BunnyCDNEnabled` | Enable BunnyCDN integration (true/false). | `false` |
| `FastlyEnabled` | Enable Fastly integration (true/false). | `false` |
| `KeyCDNEnabled` | Enable KeyCDN integration (true/false). | `false` |

### CAPTCHA

Private keys are write-only in the dashboard and settings API. A blank field preserves the saved key.

| Variable | Description | Default |
| :--- | :--- | :--- |
| `CaptchaEnabled` | Enable Captcha globally (true/false). | `false` |
| `CaptchaLoginEnabled` | Enable Captcha on login (true/false). | `false` |
| `CaptchaPlayerEnabled` | Enable Captcha on player (true/false). | `false` |
| `CaptchaType` | Type of Captcha (`recaptcha`, `hcaptcha`, `turnstile`). | Unset |
| `Captcha_Recaptcha_PrivateKey` | ReCaptcha Private Key. | Unset |
| `Captcha_Recaptcha_PublicKey` | ReCaptcha Public Key. | Unset |
| `Captcha_Hcaptcha_PrivateKey` | hCaptcha Private Key. | Unset |
| `Captcha_Hcaptcha_PublicKey` | hCaptcha Public Key. | Unset |
| `Captcha_Turnstile_PrivateKey` | Cloudflare Turnstile Private Key. | Unset |
| `Captcha_Turnstile_PublicKey` | Cloudflare Turnstile Public Key. | Unset |

### Encoding Settings

See [Encoding Quality Settings](../guide/encoding.md) for available controls.

| Variable | Description | Default |
| :--- | :--- | :--- |
| `EncodeHls240p` | Enable 240p encoding (true/false). | `true` |
| `Hls240pVideoBitrate` | Bitrate for 240p. | `600k` |
| `Hls240pCrf` | CRF for 240p. | `23` |
| `EncodeHls360p` | Enable 360p encoding (true/false). | `true` |
| `Hls360pVideoBitrate` | Bitrate for 360p. | `1200k` |
| `Hls360pCrf` | CRF for 360p. | `23` |
| `EncodeHls480p` | Enable 480p encoding (true/false). | `true` |
| `Hls480pVideoBitrate` | Bitrate for 480p. | `2500k` |
| `Hls480pCrf` | CRF for 480p. | `23` |
| `EncodeHls720p` | Enable 720p encoding (true/false). | `true` |
| `Hls720pVideoBitrate` | Bitrate for 720p. | `4500k` |
| `Hls720pCrf` | CRF for 720p. | `23` |
| `EncodeHls1080p` | Enable 1080p encoding (true/false). | `true` |
| `Hls1080pVideoBitrate` | Bitrate for 1080p. | `8000k` |
| `Hls1080pCrf` | CRF for 1080p. | `23` |
| `EncodeHls1440p` | Enable 1440p encoding (true/false). | `false` |
| `Hls1440pVideoBitrate` | Bitrate for 1440p. | `15000k` |
| `Hls1440pCrf` | CRF for 1440p. | `23` |
| `EncodeHls2160p` | Enable 2160p (4K) encoding (true/false). | `false` |
| `Hls2160pVideoBitrate` | Bitrate for 2160p. | `25000k` |
| `Hls2160pCrf` | CRF for 2160p. | `23` |

### Plugins

| Variable | Description |
| :--- | :--- |
| `EnablePluginPgsServer` | Enable PGS Subtitle Server plugin (true/false). | `false` |
| `PluginPgsServer` | URL for PGS Subtitle Server. | `http://127.0.0.1:5000` |

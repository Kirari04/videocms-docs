---
lang: en-US
title: Production Deployment
description: Deploying VideoCMS in production with Reverse Proxies
---

# Production Deployment


For production environments, it is highly recommended to run VideoCMS behind a reverse proxy to handle SSL termination, compression, and static file serving.

## Reverse Proxy Options

::: tabs
== Caddy (Recommended)
<div id="caddyfile"></div>

Caddy is the easiest way to get running with automatic HTTPS.

### `docker-compose.yaml`

```yaml
services:
  videocms:
    image: kirari04/videocms:beta
    restart: unless-stopped
    environment:
      # Required only before saving S3-compatible or SFTP mounts.
      StorageEncryptionKey: "${StorageEncryptionKey:-}"
    volumes:
      - ./videos:/app/videos
      - ./database:/app/database

  caddy:
    image: caddy:2-alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data

volumes:
  caddy_data: {}
```

Generate `StorageEncryptionKey` with `openssl rand -base64 32` before configuring remote storage, and preserve it with your backups. Local-only installations can leave it empty. Do not mount `/app/public`; frontend assets are part of the image and must change when the container is upgraded.

### `Caddyfile`

Replace `video.example.com` with your domain.

```caddyfile
video.example.com {
    # Higher body limit for direct uploads (e.g., 5GB)
    request_body {
        max_size 5G
    }
    reverse_proxy videocms:3000
}
```

VideoCMS handles player media authorization in Go using an HttpOnly cookie, so Caddy does not need any special signed URL or internal redirect configuration.

== Nginx
<div id="option-2-nginx"></div>

If you prefer Nginx, you can use the following configuration. Note that you will need to manage SSL certificates yourself.

### Nginx Configuration

```nginx
server {
    listen 80;
    server_name video.example.com;

    # Global limit (can be small)
    client_max_body_size 10M;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Resumable tus uploads. Match this to MaxUploadChunkSize.
    location /api/uploads {
        client_max_body_size 100M;
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Direct Single-File Uploads (matches MaxUploadFilesize)
    location /api/file/upload {
        client_max_body_size 5G;
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

VideoCMS handles player media authorization in Go using an HttpOnly cookie, so Nginx does not need any special signed URL or internal redirect configuration.
:::

## Resumable Upload Proxy Requirements

VideoCMS implements tus uploads inside the Go API. Reverse proxies do not need custom upload routing, but they must pass the tus methods `POST`, `HEAD`, `PATCH`, `DELETE`, and `OPTIONS` to `/api/uploads`.

Set the proxy body limit for `/api/uploads` to at least `MaxUploadChunkSize`, not the full maximum file size. If uploads repeatedly fail with `ERR_UNEXPECTED_EOF`, the most common causes are a proxy closing the PATCH body early, browser/network interruption, or a chunk size larger than the proxy allows.

The dashboard uploader chooses chunk concurrency automatically per active upload. This adaptive mode changes how many PATCH requests are active at once, but each PATCH body is still bounded by `MaxUploadChunkSize`.

Set `BaseUrl` to the public URL users open in the browser, including `https://` in production. The reverse proxy should pass the original `Host` and `X-Forwarded-Proto` headers as shown above. VideoCMS normalizes tus upload `Location` headers before returning them, but correct `BaseUrl` and proxy headers keep browser resume URLs and diagnostics consistent.

## SSL Certificates

If you are not using Caddy (which handles SSL automatically) or Cloudflare, you must secure your instance with SSL.

1.  **Certbot:** Use `certbot` on your host machine to generate certificates for your domains.
2.  **Mount Certificates:** Mount the certificate files into your Nginx container and update the Nginx config to listen on port 443 and use the certificates.

Player embeds on other websites require HTTPS. Browsers only send cross-site player media cookies when they are marked `SameSite=None; Secure`, and the `Secure` attribute requires HTTPS.

Direct media file URLs are not standalone access links. Open or embed `/v/:UUID` first so VideoCMS can issue the short-lived media cookie for that video.

---

## Mandatory Post-Deployment Security

Deploying the containers is only the first step. You **must** perform these actions immediately after your first login to ensure your server is not compromised.

### 1. Change Secret Keys
By default, the application might use insecure or placeholder keys for signing session tokens.
- Navigate to **Settings** (`/my/config`).
- Signing keys are generated securely and kept on the server. Use **Config → Security → Rotate signing keys** when deliberate rotation is needed; it signs everyone out and resets playback sessions.
- **Restart the containers** after saving.

### 2. Trust Reverse Proxy (IP Identification)
To ensure VideoCMS correctly identifies the visitor's IP address (important for logs and rate-limiting), you must enable **TrustLocalTraffic** in the settings.
- Navigate to **Settings** (`/my/config`).
- Set `TrustLocalTraffic` to `true`.
- Without this, all users will appear to have the internal IP of your Caddy/Nginx container.

### 3. Create an administrator
Run `docker compose exec videocms ./main.bin create:user` and choose administrator access. Change any legacy default password before exposing the server.

---

For a comprehensive list of security measures, including firewall configuration and secret key management, please refer to the [Post-Installation Security](./security.md) guide.

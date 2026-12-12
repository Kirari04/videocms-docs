---
lang: en-US
title: Cloudflare Setup
description: Running VideoCMS behind Cloudflare
---

# Cloudflare Setup


Cloudflare provides excellent protection and performance benefits. Here is how to configure VideoCMS to work correctly behind Cloudflare.

## 1. DNS Configuration

1.  Log in to your Cloudflare dashboard.
2.  Go to **DNS**.
3.  Create an `A` record (or `CNAME` record) for your domain:
    -   `video.example.com` -> Your Server IP
4.  Ensure the **Proxy status** is set to **Proxied** (Orange Cloud).

## 2. SSL/TLS Settings

1.  Go to **SSL/TLS** > **Overview**.
2.  Set the encryption mode to **Full** or **Full (strict)**.
    -   **Full:** Encrypts end-to-end, but allows self-signed certificates on your server.
    -   **Full (strict):** Requires a valid trusted certificate on your server (e.g., Let's Encrypt or Cloudflare Origin CA).

## 3. VideoCMS Configuration

You need to tell VideoCMS to trust the headers sent by Cloudflare so that it correctly identifies the client's IP address and protocol (HTTPS).

1.  Navigate to your VideoCMS config page (`/my/config`).
2.  Enable **Cloudflare Enabled**: Set to `true`.
3.  If another reverse proxy sits between Cloudflare and VideoCMS, configure the proxy CIDRs VideoCMS actually sees in **Trusted Proxies**. See [Post-Installation Security](./security.md#trusted-reverse-proxies).

## 4. Increase Upload Limits

Cloudflare's plan has limits on upload body sizes (e.g., 100MB on the **Free** plan). 

### Resumable tus Uploads (Recommended)
VideoCMS uses embedded tus resumable uploads for dashboard uploads.
1. **Max Upload Chunk Size**: Set `MaxUploadChunkSize` to something smaller than 100MB (e.g., `50000000` for 50MB) in your VideoCMS config.
2. This ensures that large video files are sent in request bodies that Cloudflare accepts while still resuming interrupted uploads.

### Direct API uploads
Both `/api/v2/uploads/simple` and `/api/file/upload` send the full file in a single request. Cloudflare applies these limits:
- **Free and Pro**: 100 MB per request.
- **Business**: 200 MB per request.
- **Enterprise**: Up to 5 GB in self-service settings. Contact Cloudflare for higher limits.

A zone can set a lower limit. See [Cloudflare upload limits](https://developers.cloudflare.com/network/maximum-upload-size/).

If your files exceed 100MB and you are on the Free plan, Cloudflare rejects an oversized direct upload with `413`. In this case, either use the tus upload API or bypass the proxy for a dedicated upload subdomain (e.g., `uploads.example.com` with Gray Cloud/No Proxy).

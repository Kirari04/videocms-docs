---
lang: en-US
title: Post-Installation Security
description: Securing your VideoCMS instance
---

# Post-Installation Security


After installing VideoCMS, it is critical to secure your instance before opening it to the public.

## 1. Change Default Credentials

The default admin account is created with known credentials.

1.  Log in as the default admin (`admin` / `12345678`).
2.  Go to **Users** (or Account Settings).
3.  Change the password for the `admin` user immediately.
4.  Alternatively, create a new admin user with a secure password and delete the default `admin` user.

## Signing keys and sessions

VideoCMS generates separate signing keys for account sessions and playback cookies. Startup replaces known legacy default keys with generated keys. To rotate both keys deliberately, open **Config → Security → Rotate signing keys**. Rotation takes effect immediately and ends existing account sessions and playback authorization.

Logging out revokes the current session on the server, including tokens refreshed from that session. Password or role changes revoke all sessions for that account.

CAPTCHA private keys are write-only. Leaving a private key field blank when saving settings preserves its existing value.

## Public video links

Anyone who has the unlisted video URL can open its player page, subject to player CAPTCHA settings. Treat the URL as shareable access to that video. An individual video link works independently of any [folder share](../guide/upload-video.md#share-a-folder) that contains it.

## Trusted reverse proxies

Set `TrustedProxies` to the CIDR ranges of the proxies that connect to VideoCMS. For a single IPv4 address, use a `/32` range. Enable `TrustLocalTraffic` only when you intend to trust forwarded headers from loopback, link-local, and private peers. Restart after changing network trust settings. See [Production Deployment](./production.md) for reverse proxy examples.

## Firewall & Docker

By default, **Docker bypasses UFW** by manipulating `iptables` directly. If you expose a port in your `docker-compose.yaml` (e.g., `ports: - "3000:3000"`), it will be accessible from the internet even if UFW is active.

-   **Recommendation:** Only expose ports 80 and 443 for your reverse proxy (Caddy/Nginx).
-   **Internal Services:** If you must expose the VideoCMS port to the host machine for an external Nginx setup, bind it to `127.0.0.1` so it is not accessible from the outside:
    ```yaml
    services:
      videocms:
        ports:
          - "127.0.0.1:3000:3000" # Accessible only from the host
    ```

### UFW Setup
Even if Docker bypasses it for exposed ports, a firewall is still essential for protecting other services (like SSH).

```bash
# Allow SSH
ufw allow ssh
# Allow Web Traffic
ufw allow http
ufw allow https
# Enable Firewall
ufw enable
```

## Rate limiting

Enable rate limiting to protect your API from abuse.

1.  Set **RatelimitEnabled** to `true`.
2.  Review the `RatelimitRate...` and `RatelimitBurst...` settings. The defaults are generally safe, but you may want to tune them based on your expected traffic.

## CAPTCHA

Configure CAPTCHA for login and player access, and for folder shares that require it.

1.  Register for **reCAPTCHA**, **hCaptcha**, or **Turnstile**.
2.  Enter your **Site Key** (Public Key) and **Secret Key** (Private Key) in the VideoCMS config.
3.  Enable **CaptchaEnabled** and specifically **CaptchaLoginEnabled**.

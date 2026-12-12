---
lang: en-US
title: Get Started
description: Getting started with VideoCMS locally
---

# Get Started


This guide will help you set up VideoCMS on your local machine for testing and development.

> **Production Setup:** If you are deploying to a public server with a domain name and SSL, please check our [Production Deployment Cookbook](../operations/production.md).

## System Requirements

VideoCMS is designed to be lightweight, but video encoding is resource-intensive.

-   **RAM:**
    -   **VideoCMS (All-in-One):** Uses ~50MB RAM when idle.
    -   **Encoding:** This is the main consumer. Each concurrent ffmpeg process can use significant RAM depending on the video resolution.
    -   **Minimum Recommendation:** 4GB RAM (for 1 concurrent encode).
    -   **Recommended:** 8GB+ RAM (for multiple concurrent encodes).

-   **CPU:**
    -   Encoding is CPU-bound. More cores = faster processing.
    -   **Minimum:** 2 vCPUs.
    -   **Recommended:** 4+ vCPUs for a smooth experience.

## Prerequisites

- Docker and Docker Compose installed on your machine.

## Setup

1.  **Create a directory for your VideoCMS installation:**

    ```sh
    mkdir videocms
    cd videocms
    ```

2.  **Create a `docker-compose.yaml` file:**

    Create a file named `docker-compose.yaml` with the following content.

    ```yaml
    services:
      videocms:
        image: kirari04/videocms:beta
        restart: unless-stopped
        ports:
          - "127.0.0.1:3000:3000"
        volumes:
          - ./videos:/app/videos
          - ./database:/app/database

    ```

3.  **Start the application:**

    Run the following command to start the service.

    ```sh
    docker compose up -d
    ```

## Initial Configuration

1.  Create the first account from the host terminal. Choose a unique password and answer `yes` when asked for administrator access.

    ```sh
    docker compose exec videocms ./main.bin create:user
    ```

2.  Sign in with that account at `http://localhost:3000/login`.

3.  Navigate to the Config Page at `http://localhost:3000/my/config`.

4.  **Important:** Replace the Value of `BaseUrl` with `http://localhost:3000`.

5.  Make sure to save the changes using the **save button** at the bottom of the page.

6.  Restart the container to apply the configuration changes:

    ```sh
    docker compose down
    docker compose up -d
    ```

## Next Steps

-   **Upload a Video:** Go to `http://localhost:3000/my/videos` to upload your first video.
-   **Watch Background Work:** Open **Jobs** for your own upload and encoding progress. Administrators can inspect all queues and maintenance work under **Administration → Background jobs**.
-   **Add Storage:** Keep the built-in local pool or follow [Storage Pools](../operations/storage.md) to add S3-compatible or SFTP capacity, migrations, and optional read caches.
-   **Secure your Instance:** Read the [Security Cookbook](../operations/security.md) to change default passwords and keys.
-   **Deploy to Production:** Ready to go live? See [Production Deployment](../operations/production.md).

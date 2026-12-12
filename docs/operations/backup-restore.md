---
lang: en-US
title: Backup & Restore
description: Data identification and requirements for VideoCMS backups
---

# Backup & Restore

To maintain a reliable VideoCMS instance, you must ensure that all stateful data is regularly backed up. This page identifies the specific directories and files that contain your unique data and provides recommendations for modern backup tools.

## Data to Backup

A complete backup of a VideoCMS instance must include the database, the processed media, and the environment configuration.

### 1. Database (`./database`)
The database contains all application metadata, including user accounts, video registration, folder structures, and system settings.

*   **SQLite WAL Mode:** VideoCMS uses SQLite in Write-Ahead Logging (WAL) mode. This means that data is frequently written to temporary `-wal` and `-shm` files before being merged into the main `.db` file.
*   **Backup Requirement:** To ensure a consistent and non-corrupt database backup, **the VideoCMS application should be stopped** before the database files are copied. This ensures all pending transactions are flushed to disk.

### 2. Media Assets (`./videos` and remote mounts)
This directory houses local binary data related to your videos. If you configured additional storage mounts, their S3 buckets or SFTP folders are equally part of the media backup set.

*   **Local media (`qualitys/`):** Back up the entire local mount, including imported sources and generated HLS, audio, subtitles, and thumbnails. Use the actual `FolderVideoQualitysPriv` path if customized.
*   **Upload staging (`uploads/`):** Include this directory if you intend to recover in-progress uploads, queued imports with staged files, or ready prepared downloads. Completed media and its imported sources are kept on their assigned storage mounts.
*   **Remote Mounts:** Back up or replicate each configured S3 bucket or SFTP folder according to your storage provider's procedures. VideoCMS places each file on one mount and does not provide replication itself.

### 3. Configuration & Infrastructure
The following files define your environment and should be included in your backup:
*   **`docker-compose.yaml`**: Defines your service and volume definitions.
*   **`.env`**: (Optional) If you have a customized setup using an environment file for additional configuration.
*   **`Caddyfile`**: (Optional) Your reverse proxy and SSL configuration if you are using Caddy.

If remote mounts are configured, the `StorageEncryptionKey` value is critical backup material. Restoring the database with the same key makes its encrypted mount credentials usable immediately. If the key is lost or changed, the media is not deleted, but the saved credentials cannot be decrypted; set a new key and re-enter the credentials for each affected mount before reconnecting it.

---

## Restore an installation

1. Stop VideoCMS and restore the database directory, deployment configuration, and local media from the same backup.
2. Restore any remote media to its configured bucket, object prefix, or SFTP path. Supply the original `StorageEncryptionKey` before restarting if the database contains encrypted remote credentials.
3. Start one VideoCMS instance. Check **Administration → Storage** for mount health, then play an existing video and check **Background jobs** for recovery errors.

## Recommended Backup Tools

Using a dedicated backup solution is preferred over simple file copies, as they provide essential features like deduplication, encryption, and point-in-time recovery.

### [Restic](https://restic.net/)
A fast, efficient, and secure CLI-based backup program. 
*   **Deduplication:** Only stores unique data, which is highly efficient for media libraries.
*   **Security:** Native encryption for all data at rest.
*   **Versatility:** Supports local storage, S3, SFTP, and various cloud providers.

### [Backrest](https://github.com/garethgeorge/backrest)
A modern Web UI and orchestration layer for Restic.
*   **Management:** Provides a clean interface for managing multiple Restic repositories.
*   **Scheduling:** Integrated task runner for automated backups and retention policies.
*   **Monitoring:** Dashboard for verifying backup success and health.

### [Duplicati](https://www.duplicati.com/)
A user-friendly, web-based backup client designed for cloud environments.
*   **Ease of Use:** Fully managed via a web interface.
*   **Efficiency:** Uses block-based incremental backups to minimize bandwidth and storage.
*   **Compatibility:** Supports a vast range of standard protocols and cloud storage backends.

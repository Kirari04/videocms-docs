---
lang: en-US
title: Upload Video
description: How to upload a video on VideoCMS
---

# Uploading Videos

VideoCMS provides a robust Upload Manager designed to handle multiple large video files efficiently. You can access the Upload Manager by navigating to the **Videos** section in your dashboard and clicking on the upload action.

## Adding Files to the Queue

There are two primary ways to add video files to your upload queue:

1.  **Drag and Drop**: Simply drag video files (MP4, MKV, AVI, etc.) from your computer and drop them directly onto the dashed dropzone area.
2.  **File Picker**: Click anywhere within the dropzone to open your browser's file selection dialog. You can select multiple files at once.

Before uploading, ensure you are in the correct **Target Folder**. The breadcrumbs above the dropzone show exactly where your videos will be stored.

## Upload Configuration

Dashboard uploads use adaptive chunk concurrency automatically. VideoCMS starts conservatively, measures accepted upload throughput, increases concurrency when it helps, and backs off if the browser connection stalls or chunks need retries.

The server setting `MaxUploadChunkSize` still controls the maximum tus PATCH request body size. Your reverse proxy limit for `/api/uploads` must be at least that value.

## Managing the Upload Queue

Once files are added to the queue, they will appear in the **Upload List** on the right side of the screen.

1.  **Start Upload**: Click the **Start Upload** button in the top right to begin processing the queue.
2.  **Monitor Progress**: Each file in the list will show its individual progress, upload speed, and status.
3.  **Queue Actions**:
    -   **Clear Done**: Removes all successfully uploaded items from the list to declutter your view.
    -   **Retry Errors**: Quickly restarts any uploads that failed due to network interruptions.

## Share a folder

In **Videos**, open a folder's **Share folder** action and select **Create share link**. Choose whether visitors can view and download, upload only, or do both. The share covers the folder and its subfolders, and visitors can open the link without a VideoCMS account.

You can require a password, add CAPTCHA when a provider is configured, and set an expiration. Upload-enabled shares can limit each video and the total size of the folder tree, including pending uploads. Guest uploads count toward the folder owner's storage allowance.

Allow public upload links only when visitors should be able to open their uploaded videos independently of the share. To revoke access through a share, delete that share from **Share folder**. Existing individual public video links continue to work.

## Automated Uploads (API)

Integrations can use an API key to send a single multipart request to `POST /api/v2/uploads/simple`. VideoCMS queues the import and returns `202 Accepted` with a job URL in the `Location` header. Keep using `POST /api/file/upload` if an existing integration depends on its synchronous response.

### Basic Integration Example

To upload a video using `curl` and an API Key:

```bash
curl -i -X POST https://video.example.com/api/v2/uploads/simple \
  -H "Authorization: Bearer ak_your_api_key" \
  -F "file=@/path/to/your/video.mp4" \
  -F "Name=My Awesome Video" \
  -F "ParentFolderID=0"
```

### Key Considerations
- **Body Limits**: Check `MaxPostSize`, `MaxUploadFilesize`, and the reverse-proxy body limit. `MaxPostSize` applies to the whole v2 multipart request. See [Production Deployment](../operations/production.md).
- **Reliability**: For extremely large files (several GBs) or unstable connections, the dashboard's tus resumable uploader is recommended because interrupted uploads can resume.
- **API Keys**: Manage your keys in **Settings > API Management**.

::: tip More Info
For full details on the upload payloads, check the [API Reference](../reference/api.md).
:::

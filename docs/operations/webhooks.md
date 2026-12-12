---
lang: en-US
title: Player Webhooks
description: Report playback progress to an external service.
---

# Player Webhooks

Player webhooks report playback progress for analytics or integrations such as a learning management system. While a video plays, the browser sends progress to VideoCMS. VideoCMS forwards each event to the configured target from the server.

## Configuration Fields

| Field | Description |
| --- | --- |
| **URL** | The public HTTP or HTTPS endpoint that receives the event. |
| **Request Field** | The query parameter to read from the player URL. |
| **Response Field** | The multipart field name for the query parameter's value. |
| **RPM** | Requests per minute while the video is playing. |

## Example

Set **URL** to `https://lms.example.com/video-tracking`, **Request Field** to `student`, **Response Field** to `student_id`, and **RPM** to `2`. Open a player URL such as `https://video.example.com/v/VIDEO_UUID?student=42`.

Your target receives a `POST` with these `multipart/form-data` fields:

| Field | Example value |
| --- | --- |
| `uuid` | `VIDEO_UUID` |
| `position` | `15.4` seconds |
| `student_id` | `42` |

For example, an Express endpoint can parse the fields with Multer:

```javascript
const express = require('express');
const multer = require('multer');

const app = express();
const parseFields = multer().none();

app.post('/video-tracking', parseFields, (req, res) => {
  const { uuid, position, student_id } = req.body;
  console.log({ uuid, position, student_id });
  res.sendStatus(204);
});

app.listen(3000);
```

The target must be reachable by the VideoCMS server. VideoCMS blocks private network destinations and gives the request a ten-second deadline. Because the request is server-to-server, the target can accept it without browser CORS headers. Playback position and the custom field originate in the viewer's browser. Validate them before using them to grant access or record completion.

See the [API Reference](../reference/api.md#player-streaming) for player dispatch.

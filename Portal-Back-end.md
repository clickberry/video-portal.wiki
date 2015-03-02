# Encoding Process

## Introduction
The Back-end it is worker role which encode video files and create screenshots by parameters received from the Middle-end.

## Encoder pipeline
![](https://github.com/clickberry/video-portal/blob/master/wiki/images/backend-schema.png)

| Code | State     | Description                |
|------|-----------|----------------------------|
| 0    | Completed | Encoder step is succesful. |
| 1    | Cancelled | Encode was cancelled       |
| 2    | Failed    | Encoder step is failing    |
| 3    | Hanging   | Encoder is hanging         |
| 4    | Deleted   | Video file is not found    |

## Get TaskId
Sends HttpRequest to the Middle-end for receive TaskId, type of task ("task/video" or "task/screenshot") and url for receive encode parameters.
HTTP method: **POST** /api/tasks

| Code | State     | Description                |
|------|-----------|----------------------------|
| 0    | Completed | Encoder step is succesful. |
| 1    | Cancelled | Encode was cancelled       |
| 2    | Failed    | Encoder step is failing    |
| 3    | Hanging   | Encoder is hanging         |
| 4    | Deleted   | Video file is not found    |

## Get Task
Sends HttpRequest to the Middle-end for receive encode parameters.
HTTP method: **GET** (received url)

## Download
Downloads video file for encode from the blob.

## Encode
Encodes video file or create screenshot by ffmpeg with received parameters. Sends to the Middle-end value of the progress encode in percent.
HTTP method: **PUT**  (received url)

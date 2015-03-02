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

| Parameter | Type   | Description    | Example |
|-----------|--------|----------------|---------|
| Progress  | String | Progress value | 53      |

## Upload
Uploads encoded video file to the blob.

## Finish
Sends HttpRequest to the Middle-end for inform that processing task is finished.
HTTP method: **DELETE** (received url)

| Parameter | Type   | Description            | Example                            |
|-----------|--------|------------------------|------------------------------------|
| Result    | String | Result                 | Completed/Failed/Cancelled/Hanging |
| Message   | String | Error Message.         | <% Error Message %>                |
| FileHash  | String | Destination file hash. | bda1dad4eca34139b9aed45f64a8b5c4   |

# Supported Media

## Description
This is documentation section for multimedia formats supported by Portal .NET.

## Overview
Uploaded multimedia files are processed with MediaInfo library.

## Output
In dependence on input video resolution, will calculated different output resolutions.
Coefficient values:

| Height | k     |
|--------|-------|
| 1080   | 3     |
| 720    | 2     |
| 480    | 1.334 |
| 360    | 1     |

Parameters description:

| Parameter | Description                                           |
|-----------|-------------------------------------------------------|
| Width     | Width of the video frame input video file             |
| Height    | Height of the video frame input video file            |
| newWidth  | Width which will be added to output resolutions list  |
| newHeight | Height which will be added to output resolutions list |

AspectRatio = Width / Height.
If Height > 1080 then newHeight = Height and newWidth  = Width
For each value of k in dependence on Height:
newHeight = Height / k;
newWidth = newHeight * aspectRatio.

## MediaInfo
Input video metadata adjusted for encoding and  these parameters pass to the ffmpeg.

### Video
#### Video Stream
If the video strem count not equal 1 then video file is not supported.

#### Multiplicity
If the width or height is not the multiplicity of value, then it cut.

| Constraint | Value |
|------------|-------|
| Mul        | 2     |

#### Width
If value out of bounds then video file is not supported.

| Constraint | Value |
|------------|-------|
| MaxWidth   | 32766 |
| MinWidth   | [Mul](#Multiplicity)   |

#### Height
If value out of bounds then video file is not supported.

|  Constraint |  Value |
|-------------|--------|
| MaxHeight   | 32766  |
| MinHeight   | [Mul](#Multiplicity) |

#### Video Bitrate
If video bitrate less or equal **MinVideoBitrate** then video file is not supported.

|  Constraint     |  Value |
|-----------------|--------|
| MinVideoBitrate | 0      |

For different video frame size and values of bitrate, the input value of bitrate adjust with specific values.

________**Constraint**____________________________________________**Value**_____________________

| Size         | Bitrate(kBit/sec) | Input value more Bitrate(kBit/sec) | Input value less or equal Bitrate |
|--------------|-------------------|------------------------------------|-----------------------------------|
| >= 1920*1080 | 8000              | 8000                               | Input value                       |
| >= 1280*720  | 5000              | 5000                               | Input value                       |
| >= 854*480   | 2500              | 2500                               | Input value                       |
| < 854*480    | 1000              | 1000                               | Input value                       |

#### Frame Rate
If framerate mode is Variable and frame rate is 0 then framerate set FrameRate. If value out of bounds then framerate set MaxFrameRate or MinFrameRate respectively.

|  Constraint  |  Value |
|--------------|--------|
| FrameRate    | 25     |
| MaxFrameRate | 60     |
| MinFrameRate | 10     |

#### Key Frame Rate
If value out of bounds then key framerate set DefaultKeyFrameRate.

|  Constraint         |  Value |
|---------------------|--------|
| DefaultKeyFrameRate | 10     |
| MaxKeyFrameRate     | 60     |
| MinKeyFrameRate     | 1      |

#### Media Container
If value is not exist  then video file is not supported.

#### Video Codec
If value is not exist  then video file is not supported. Depending on the format in which video will be encoded is set video codec.

|  Media Container |  Video Codec |
|------------------|--------------|
| Mp4              | Avc          |
| Webm             | Vp8          |

#### Video Profile
Only for Mp4 format. Depending on video profile of the original video set Baseline or Main profiles.

|  Input Profile |  Output Profile |
|----------------|-----------------|
| Baseline       | Baseline        |
| any other      | Main            |

#### Rotation
Depending on the value swaps the width(w) and height(h).

| Degree |  Width | Height |
|--------|--------|--------|
| 0      | w      | h      |
| 90     | h      | w      |
| 180    | w      | h      |
| 270    | h      | w      |

### Audio 
#### Audio Stream
If the audio strem count more 1 then video file is not supported.

#### Audio Channels
If audio channels is not equal 1, 2 or 6 then video file is not supported.

#### Audio Bitrate
If audio bitrate less or equal MinVideoBitrate then video file is not supported.

|  Constraint     |  Value |
|-----------------|--------|
| MinAudioBitrate | 0      |

If audio bitrate less (audio samplerate)*(audio channels) then video file is not supported.
If audio bitrate less or equal DefaultAudioBitrateOneChannel then audio bitrate set is DefaultAudioBitrateOneChannel.

|  Constraint                   |  Value |
|-------------------------------|--------|
| DefaultAudioBitrateOneChannel | 64000  |

For different video frame size and values of bitrate, the input value of the adudio bitrate adjust with specific values.

#### Video frame size more or equal 1280*720
**Video frame size more or equal 1280*720**
___________**Constraint**________________________________________________**Value**______________________

| Audio channel | Audio Bitrate(kBit/sec) | Input value more Bitrate(kBit/sec) | Input value less or equal Bitrate |
|---------------|-------------------------|------------------------------------|-----------------------------------|
| 1             | 128                     | 128                                | Input value                       |
| 2             | 384                     | 384                                | Input value                       |
| 6             | 512                     | 512                                | Input value                       |

**Video frame size less 1280*720**
___________**Constraint**________________________________________________**Value**_______________________

| Audio channel | Audio Bitrate(kBit/sec) | Input value more Bitrate(kBit/sec) | Input value less or equal Bitrate |
|---------------|-------------------------|------------------------------------|-----------------------------------|
| 1             | 64                      | 64                                 | Input value                       |
| 2             | 128                     | 128                                | Input value                       |
| 6             | 196                     | 196                                | Input value                       |

#### Audio Codec
If exist audio stream and value is not exist  then video file is not supported. Depending on the format in which video will be encoded is set audio codec.

|  Media Container |  Video Codec |
|------------------|--------------|
| Mp4              | Aac          |
| Webm             | Vorbis       |

### Screenshot
#### Width
If value out of bounds then video file is not supported.

| Constraint | Value |
|------------|-------|
| MaxWidth   | 32766 |
| MinWidth   | 2     |

#### Height
If value out of bounds then video file is not supported.

|  Constraint |  Value |
|-------------|--------|
| MaxHeight   | 32766  |
| MinHeight   | 2      |

#### Time Offset
Set time offset related of video duration for generate screenshot.

|  Constraint       |  Value |
|-------------------|--------|
| RelatedTimeOffset | 0.3    |
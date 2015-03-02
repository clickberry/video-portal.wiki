Portal Web Services requires authentication. This forces client to provide Portal server with user credentials.

# GET
Receives a specified video task data by worker. This web method requires authentication.

### Request
HTTP | Value
:-- | :-- 
Method | GET 
URL | /api/tasks/{id}/video

### Response
HTTP | Value | Description
:-- | :-- | :--
Content-Type | <ul><li>task/video</li><li>task/screenshot</li></ul> | Task type

**Data**

Value | Example | Description
:-- | :-- | :--
SourceUri | http://blob.cloudapp.net/file.mp4 | Original video uri. 
MediaContainer | mp4 | Media container
VideoCodec | avc | Video codec
AudioCodec | mp3 | Audio codec 
VideoBitrate | 3000 | Video bitrate, kbps
AudioBitrate | 192 | Audio bitrate, kbps 
VideoFrameRate | 29.97 | Video frame rate
VideoKeyFrameRate | 10 | Video key frame rate
VideoWidth | 1920 | Video width 
VideoHeight | 1080 | Video height 
VideoProfile | baseline | Video profile 
CopyVideo | <ul><li>true</li><li>false</li></ul> | Defines whether video copy required 
CopyAudio | <ul><li>true</li><li>false</li></ul> | Defines whether audio copy required 
ContentType | video/mp4 | File content type

# PUT
Updates a specified video task state by worker. This web method requires authentication.

### Request
HTTP | Value
:-- | :-- 
Method | PUT 
URL | /api/tasks/{id}/video

**Body**

Param | Type | Example | Description
:--- | :--- | :--- | :---
State | String | <ul><li>Processing</li><li>Hanging</li></ul> | State 
Progress | String | 42 | Progress value 

# Delete
Removes a selected task by worker. This web method requires authentication.

### Request
HTTP | Value
:-- | :-- 
Method | DELETE 
URL | /api/tasks/{id}/video

**Body**

Param | Type | Example | Description
:--- | :--- | :--- | :---
Result | String | <ul><li>Completed</li><li>Failed</li><li>Cancelled</li></ul> | Result 
Message | String | <% FFmpeg Message %> | Description 
FileHash | String | bda1dad4eca34139b9ced45f64a8b5c4 | Destination file hash

Portal Web Services requires authentication. This forces client to provide Portal server with user credentials.

# GET
Receives a specified video task data by worker. This web method requires authentication.

### Request
HTTP | Value | Description
:-- | :-- | :--
Method | GET | 
URL | /api/tasks/{id}/video

### Response
HTTP | Value
:-- | :--
Content-Type | <ul><li>task/video</li><li>task/screenshot</li></ul> | Task type

Value | Example | Description
:-- | :-- | :--
SourceUri | E.g., http://blob.cloudapp.net/file.mp4 | Original video uri. 
MediaContainer | E.g., mp4 | Media container
VideoCodec | E.g., avc | Video codec
AudioCodec | E.g., mp3 | Audio codec 
VideoBitrate | E.g., 3000 | Video bitrate, kbps
AudioBitrate | E.g., 192 | Audio bitrate, kbps 
VideoFrameRate | E.g., 29.97 | Video frame rate
VideoKeyFrameRate | E.g., 10 | Video key frame rate
VideoWidth | E.g., 1920 | Video width 
VideoHeight | E.g., 1080 | Video height 
VideoProfile | E.g., baseline | Video profile 
CopyVideo | <ul><li>true</li><li>false</li></ul> | Defines whether video copy required 
CopyAudio | <ul><li>true</li><li>false</li></ul> | Defines whether audio copy required 
ContentType | E.g., video/mp4 | File content type

# PUT
Updates a specified video task state by worker. This web method requires authentication.

Portal Web Services requires authentication. This forces client to provide Portal server with user credentials.

# GET
Receives a specified video task data by worker. This web method requires authentication.

### Request
HTTP | Example Value | Description
:-- | :-- | :--
Method | GET | 
URL | /api/tasks/{id}/video
Content-Type | task/video | Task type
SourceUri | http://blob.cloudapp.net/file.mp4 | Original video uri. 
MediaContainer | mp4 | Media container



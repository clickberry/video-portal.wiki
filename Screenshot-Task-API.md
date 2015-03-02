Portal Web Services requires authentication. This forces client to provide Portal server with user credentials.

# GET
Receives a specified screenshot task data by worker. This web method requires authentication.

### Request
HTTP | Value
:-- | :-- 
Method | GET 
URL | /api/tasks/{id}/screenshot

### Response
HTTP | Value | Description
:-- | :-- | :--
Content-Type | task/screenshot | Task type

**Data**

Value | Example | Description
:-- | :-- | :--
SourceUri | http://blob.cloudapp.net/file.mp4 | Original video uri. 
TimeOffset | 22.456 | Time offset in seconds 
ImageFormat | jpeg | Image format 
ImageWidth | 1920 | Image width
ImageHeight | 1080 | Image height 
ContentType | image/jpeg | File content type 

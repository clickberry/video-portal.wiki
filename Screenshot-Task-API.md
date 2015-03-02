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

# PUT
Updates a specified screenshot task state by worker. This web method requires authentication.

### Request
HTTP | Value
:-- | :-- 
Method | PUT 
URL | /api/tasks/{id}/screenshot

**Body**

Param | Type | Example | Description
:--- | :--- | :--- | :---
State | String | <ul><li>Processing</li><li>Hanging</li></ul> | State 
Progress | String | 42 | Progress value 

# DELETE
Removes a selected task by worker. This web method requires authentication.

### Request
HTTP | Value
:-- | :-- 
Method | DELETE 
URL | /api/tasks/{id}/screenshot

**Body**

Param | Type | Example | Description
:--- | :--- | :--- | :---
Result | String | <ul><li>Completed</li><li>Failed</li><li>Cancelled</li></ul> | Result 
Message | String | <% Error Message %> | Description
FileHash | String | bda1dad4eca34139b9aed45f64a8b5c4 | Destination file hash 

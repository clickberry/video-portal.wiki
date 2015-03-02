Portal Web Services requires authentication. This forces client to provide Portal server with user credentials.

# POST
Requests a new task by worker. This web method sets authentication cookies.

### Request
HTTP | Value | Description
:-- | :-- | :---
Method | POST | 
URL | /api/tasks | 
Accept | <ul><li>task/video</li><li>task/screenshot</li></ul> | Accepted task types
User-Agent | E.g., FFmpeg/1.0.0 (Windows NT 6.1; WOW64) | Backend identifier

### Response
HTTP | Value | Description
:-- | :-- | :--- 
[Status Code](Status-Codes) | <ul><li>201</li><li>204</li></ul> | 
Content-Type | <ul><li>task/video</li><li>task/screenshot</li></ul> | Task type 
Location | http://{middle-end}/api/tasks/{id}/video | Task data uri 

#### Data
Value | Example | Description
:-- | :-- | :--
TaskId | 213123213345345345 | Task identifier 

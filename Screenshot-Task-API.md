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

In order to provide custom content for user projects, e.g. user images, Portal provides clients with file I/O interface.

# POST
Adds a new file to the Portal.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/files
Content-Type | multipart/form-data
Cookie | [cbat](Authentication#cookies)
Body | [File Upload](File Upload DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>201</li></ul>
Body | [File](File DTO)

# GET
Gets a file from Portal by identifier.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/files/{id}
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>
Body | [File](File DTO)

# DELETE
Deletes an user file by identifier.

### Request
HTTP | Value
:-- | :--
Method | DELETE
URL | /api/files/{id}
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>

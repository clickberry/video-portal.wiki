Provides comments tasks such as adding, getting, editing and deleting comments.

# POST
Creates new comment.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/projects/{projectId}/comments
Content-Type | application/x-www-form-urlencoded
Cookie | [cbat](Authentication#cookies)
Body | [Comment](Comment DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>201</li><li>400</li><li>401</li><li>403</li><li>404</li></ul>
Body | [Comment](Comment DTO)

# GET-LIST
Returns all comments for concrete project.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/projects/{projectId}/comments

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>403</li><li>404</li></ul>
Body | List of [Comment](Comment DTO)

# PUT
Update comment.

### Request
HTTP | Value
:-- | :--
Method | PUT
URL | /api/projects/{projectId}/comments/{comentId}
Content-Type | application/x-www-form-urlencoded
Cookie | [cbat](Authentication#cookies)
Body | [Comment](Comment DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li><li>403</li><li>404</li></ul>
Body | [Comment](Comment DTO)

# DELETE
Removes comment.

### Request
HTTP | Value
:-- | :--
Method | DELETE
URL | /api/projects/{projectId}/comments/{comentId}
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>403</li><li>404</li></ul>

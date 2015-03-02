Provides ability to create external project in one request.

# POST
Creates new external project on the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/projects/external
Content-Type | multipart/form-data
Cookie | [cbat](Authentication#cookies) (User role)
Body | [External Project](External Project DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>201</li><li>400</li><li>401</li></ul>
Body | [Project](Project DTO)


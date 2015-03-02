Provides projects video management.

# POST
Adds a project video to the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/projects/{id}/video/file
Content-Type | multipart/form-data
Cookie | [cbat](Authentication#cookies)
Body | [Video File Upload](Video File Upload DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>201</li><li>400</li><li>401</li><li>403</li><li>404</li><li>409</li><li>413</li></ul>
Body | [Project Video](Project Video DTO)


Provides projects screenshot management.

# POST
Adds a project screenshot file to the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/projects/{id}/screenshot
Content-Type | multipart/form-data
Cookie | [cbat](Authentication#cookies)
Body | [Screenshot Upload](Screenshot Upload DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>201</li><li>400</li><li>401</li><li>403</li><li>404</li><li>409</li><li>413</li></ul>
Body | [Project Screenshot](Project Screenshot DTO)

# GET
Gets a project screenshot file from the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/projects/{id}/screenshot
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>403</li><li>404</li></ul>
Body | [Project Screenshot](Project Screenshot DTO)

# DELETE
Deletes a project screenshot from the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | DELETE
URL | /api/projects/{id}/screenshot
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>403</li><li>404</li></ul>

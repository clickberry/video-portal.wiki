Provides projects avsx management.

# POST
Adds a project avsx file to the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/projects/{id}/avsx
Content-Type | multipart/form-data
Cookie | [cbat](Authentication#cookies)
Body | [Avsx Upload](Avsx Upload DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>201</li><li>400</li><li>401</li><li>403</li><li>404</li><li>409</li><li>413</li></ul>
Body | [Project Avsx](Project Avsx DTO)

# GET
Gets a project avsx file from the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/projects/{id}/avsx
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>403</li><li>404</li></ul>
Body | [Project Avsx](Project Avsx DTO)

# DELETE
Removes a project avsx from the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | DELETE
URL | /api/projects/{id}/avsx
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>403</li><li>404</li></ul>

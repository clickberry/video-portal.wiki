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

# POST-BY-HASH
`Obsolete` Adds a project video to the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/projects/{id}/video/hash
Content-Type | application/x-www-form-urlencoded
Cookie | [cbat](Authentication#cookies)
Body | [Video Hash Upload](Video Hash Upload DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>201</li><li>400</li><li>401</li><li>403</li><li>404</li><li>409</li><li>413</li></ul>
Body | [Project Video](Project Video DTO)

# GET
Gets a project video source from the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/projects/{id}/video
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>403</li><li>404</li></ul> 
Body | [Project Video](Project Video DTO)

# DELETE
Removes a project video from the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | DELETE
URL | /api/projects/{id}/video
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>403</li><li>404</li></ul> 

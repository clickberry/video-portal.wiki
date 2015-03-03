Provides external projects management.

# POST
Adds a project external data to the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/projects/{id}/external
Cookie | [cbat](Authentication#cookies)
Body | [External Video](External Video DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>201</li></ul>
Body | [External Video](External Video DTO)

# GET
Gets a project external data from the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/projects/{id}/external
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>
Body | [External Video](External Video DTO)

# DELETE
Deletes a project external data from the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | DELETE
URL | /api/projects/{id}/external
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>

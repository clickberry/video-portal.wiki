Provides projects management facilities.

# POST
Creates new user project on the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/projects
Content-Type | application/x-www-form-urlencoded
Cookie | [cbat](Authentication#cookies)
Body | [Project](Project DTO) 

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>201</li><li>400</li><li>401</li></ul>
Body | [Project](Project DTO)

# GET
Returns user specified project.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/projects/{id}
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li><li>403</li><li>404</li></ul>
Body | [Project](Project DTO)

# GET-LIST
Returns user's projects.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/projects
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li></ul>
Body | List of [Project](Project DTO)

# PUT
Update user specified project.

### Request
HTTP | Value
:-- | :--
Method | PUT
URL | /api/projects/{id}
Content-Type | application/x-www-form-urlencoded
Cookie | [cbat](Authentication#cookies)
Body | [Project](Project DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li><li>403</li><li>404</li></ul>

# DELETE
Removes user specified project from the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | DELETE
URL | /api/projects/{id}
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>403</li><li>404</li></ul>

Provides b2b clients management.

# POST
Registers a new client.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/clients
Content-Type | application/x-www-form-urlencoded
Body | [Register Client](Register Client DTO) 

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>201</li><li>400</li><li>409</li></ul>
Body | [Client Profile](Client Profile DTO)

# GET
Gets an client profile information.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/clients
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>403</li><li>404</li></ul>
Body | [Client Profile](Client Profile DTO)

# PUT
Updates client profile information.

### Request
HTTP | Value
:-- | :--
Method | PUT
URL | /api/clients
Content-Type | application/x-www-form-urlencoded
Cookie | [cbat](Authentication#cookies)
Body | [Client Profile](Client Profile DTO) 

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>403</li><li>404</li></ul>
Body | [Client Profile](Client Profile DTO)

# DELETE
Deletes a client from Portal.

### Request
HTTP | Value
:-- | :--
Method | DELETE
URL | /api/clients
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>404</li></ul>

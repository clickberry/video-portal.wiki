Provides user roles management.

# POST
Adds a new role to the user account.

### Request
HTTP | Value | Description
:-- | :-- | :--
Method | POST | 
URL | /api/users/{id}/roles | 
Content-Type | application/x-www-form-urlencoded | 
Cookie | [cbat](Authentication#cookies) | SuperAdministrator role
Body | [Portal Role](Portal Role DTO) | 

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>201</li></ul>
Body | [Portal Role](Portal Role DTO)

# GET
Gets a list of user roles.

### Request
HTTP | Value | Description
:-- | :-- | :-- 
Method | GET | 
URL | api/user/{id}/roles | 
Cookie | [cbat](Authentication#cookies) | SuperAdministrator role

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>
Body | List of [Portal Role](Portal Role DTO)

# DELETE
Removes an user role.

### Request
HTTP | Value | Description
:-- | :-- | :--
Method | DELETE | 
URL | /api/users/{id}/roles | 
Content-Type | application/x-www-form-urlencoded | 
Cookie | [cbat](Authentication#cookies) | SuperAdministrator role
Body | [Portal Role](Portal Role DTO) | 

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>

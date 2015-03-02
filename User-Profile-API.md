Provides account profile management.

# POST
Registers a new user.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/accounts/profile
Content-Type | application/x-www-form-urlencoded
Body | [Register User Data](Register User Data DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>
Body | [User Profile ](User Profile DTO)

# GET
Gets an user profile information.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/accounts/profile
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>
Body | [User Profile ](User Profile DTO)

# PUT
Updates user profile information.

### Request
HTTP | Value
:-- | :--
Method | PUT
URL | /api/accounts/profile
Content-Type | application/x-www-form-urlencoded
Cookie | [cbat](Authentication#cookies)
Body | [Update User Data](Update User Data DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>
Body | [User Profile ](User Profile DTO)

# DELETE
Deletes an user on Portal.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/accounts/profile
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>
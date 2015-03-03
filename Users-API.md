Provides list of users.

# GET-LIST
Gets a list of users.

### Request
HTTP | Value | Description
:-- | :-- | :-- 
Method | GET | 
URL | /api/users | 
Cookie | [cbat](Authentication#cookies) | SuperAdministrator role

#### Query Parameters

Param | Description | Required 
:-- | :-- | :-- 
userName | Get user whose user name contains 'userName' | *True*


### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>
Body | List of [Role Member](Role Member DTO)

# GET
Gets an user.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/users/{id}

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>404</li></ul>
Body | [User Info](User Info DTO)

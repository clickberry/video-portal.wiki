Portal Web Services requires authentication. This forces client to provide portal server with user credentials.

# POST
Logs an user on by e-mail / password pair.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/accounts/session
Content-Type | application/x-www-form-urlencoded
Body | [Login Data](Login Data DTO)


### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>403</li></ul>
Body | [Authentication Token](Authentication Token DTO)

# DELETE
Logs an user off.

### Request
HTTP | Value
:-- | :--
Method | DELETE
URL | /api/accounts/session
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>
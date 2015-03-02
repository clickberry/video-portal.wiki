Portal Web Services requires authentication. This API provides authentication management for clients by using tokens.

# POST
Logs an user on by using security Token.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/accounts/ipsession
Content-Type | application/x-www-form-urlencoded
Body | [IP Login Data](IP Login Data DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>403</li><li>429</li><li>502</li></ul>
Body | [Authentication Token](Authentication Token DTO)

# DELETE
Logs an user off.

### Request
HTTP | Value
:-- | :--
Method | DELETE
URL | /api/accounts/ipsession
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>
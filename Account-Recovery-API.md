Provides account password recovery functionality.

# SEND EMAIL
Sends recovery email letter.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/accounts/recovery
Content-Type | application/x-www-form-urlencoded
Body | [Password Recovery Data](Password Recovery Data DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>201</li><li>404</li></ul>


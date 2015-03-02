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

# VALIDATE LINK
Validates recovery link.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/accounts/recovery/validate
Query | [Link Validation Data](Link Validation Data DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>404</li><li>410</li></ul>

# PUT
Updates account password.

### Request
HTTP | Value
:-- | :--
Method | PUT
URL | /api/accounts/recovery
Content-Type | application/x-www-form-urlencoded
Body | [Reset Password Data](Reset Password Data DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>404</li><li>410</li></ul>

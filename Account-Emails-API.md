Provides account e-mail addresses management.

# POST
Sets a e-mail address to the current account.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/accounts/emails
Content-Type | application/x-www-form-urlencoded
Cookie | [cbat](Authentication#cookies)
Body | [Account Email](Account Email DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>201</li><li>400</li><li>401</li><li>409</li></ul>
Body | [Account Email](Account Email DTO)


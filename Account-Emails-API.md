Provides account e-mail addresses management.

# POST
Sets or updates a e-mail address to the current account.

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

# GET
`Obsolete` Gets a list of current account e-mails.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/accounts/emails
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>
Body | List of [Account Email](Account Email DTO)

# PUT
Changes the password for the current account e-mails.

### Request
HTTP | Value
:-- | :--
Method | PUT
URL | /api/accounts/emails
Content-Type | application/x-www-form-urlencoded
Cookie | [cbat](Authentication#cookies)
Body | [Account Password](Account Password DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li></ul>

# DELETE
`Obsolete` Removes e-mail address from the account.

### Request
HTTP | Value
:-- | :--
Method | PUT
URL | /api/accounts/emails
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>400</li></ul>
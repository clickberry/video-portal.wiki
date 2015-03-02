Provides user memberships management.

# DELETE
Deletes an user membership.

### Request
HTTP | Value | Description
:-- | :-- | :--
Method | DELETE | 
URL | /api/accounts/profile/memberships/{provider} | Where `{provider}` is [Identity Type Id](Identity Type Enum)
Cookie | [cbat](Authentication#cookies) | 

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>404</li></ul>

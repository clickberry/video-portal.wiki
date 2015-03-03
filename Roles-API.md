Provides portal user's roles management.

# GET
Provides list of editable user roles. 

### Request
HTTP | Value | Description
:-- | :-- | :--
Method | GET | 
URL | /api/roles | 
Cookie | [cbat](Authentication#cookies) | SuperAdministrator role

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</ul>
Body | List of [Portal Role](Portal Role DTO)

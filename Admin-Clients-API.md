Provides clients management for administrators.

# GET-LIST
Gets list of all clients.

### Request
HTTP | Value | Description
:-- | :-- | :-- 
Method | GET | 
URL | /api/admin/clients{?ODataQueryOptions} | 
Cookie | [cbat](Authentication#cookies) | Roles: Administrator

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li></ul>
Body | List of [Admin Client](Admin Client DTO)


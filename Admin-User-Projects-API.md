Provides list of user projects for admins.

# GET-LIST
Queries specified user projects.

### Request
HTTP | Value | Description
:-- | :-- | :-- 
Method | GET | 
URL | /api/admin/users/{id}/projects{?ODataQueryOptions} | 
Cookie | [cbat](Authentication#cookies) | Roles: Administrator, SuperAdministrator

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li><li>404</li></ul>
Body | List of [Admin Project](Admin Project DTO)


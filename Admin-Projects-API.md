Provides projects management for admins.

# GET
Queries all projects in two formats: `json` and `csv`. For `csv` format use `$format=csv` OData query option or `Accept: text/csv` header.

### Request
HTTP | Value | Description
:-- | :-- | :-- 
Method | GET | 
URL | /api/admin/projects{?ODataQueryOptions} | 
Cookie | [cbat](Authentication#cookies) | Roles: Administrator, SuperAdministrator

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>202</li><li>202</li><li>400</li><li>401</li><li>406</li></ul>
Location | URI for future CSV file (CSV only).
Body | List of [Admin Project](Admin Project DTO)

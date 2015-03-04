Provides users management for admins.

# GET-LIST
Queries all users in two formats: `json` and `csv`. For `csv` format use `$format=csv` OData query option or `Accept: text/csv` header.

### Request
HTTP | Value | Description
:-- | :-- | :-- 
Method | GET | 
URL | /api/admin/users{?ODataQueryOptions} | 
Cookie | [cbat](Authentication#cookies) | Roles: Administrator, SuperAdministrator

#### ODataQueryOptions
This API supports [OData query options](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/supporting-odata-query-options).

Param | Type | Description | Validation
:-- | :-- | :-- | :-- 
$top | Int32 | Maximum number of elements to select. | 0 <= value <= 100
$skip | Int32 | Number of elements to skip. | 0 <= value <= Int32.Max
$orderby | String | Sorts the results, e.g. `UserName asc`. | {UserName\|Created\|ProductType} [asc\|desc]
$inlinecount | String | Tells server to include into the response total number of items by wrapping results into the object of the following format: `{Items: items, Count: count}` | allpages
$filter | String | Filters the results, based on a Boolean condition. e.g., `UserName eq 'Alex'`. Conditions can be concatenated with `and` operator. | {UserName \| Email \| ProductType \| Created} {eq\|lt\|le\|gt\|ge} *Value* 
$format | String | Defines csv format of the results. Optional parameter. | csv

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>202 (CSV only)</li><li>400</li><li>401</li><li>406</li></ul>
Location | URI for future CSV file (CSV only)
Body | List of [Admin User](Admin User DTO)

# GET
Returns user by id.

### Request
HTTP | Value | Description
:-- | :-- | :-- 
Method | GET | 
URL | /api/admin/users/{id} | 
Cookie | [cbat](Authentication#cookies) | Roles: Administrator, SuperAdministrator

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li><li>404</li></ul>
Location | URI for future CSV file (CSV only)
Body | [Admin User](Admin User DTO)

# SET-PASSWORD
Sets a new user password.

### Request
HTTP | Value | Description
:-- | :-- | :-- 
Method | PUT | 
URL | /api/admin/users/{id} | 
Content-Type | application/x-www-form-urlencoded | 
Cookie | [cbat](Authentication#cookies) | SuperAdministrator role
Body | [Admin Set User Password](Admin Set User Password DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li><li>403</li><li>404</li></ul>

# DELETE
Deletes specified user from the Online Storage.

### Request
HTTP | Value | Description
:-- | :-- | :-- 
Method | DELETE | 
URL | /api/admin/users/{id} | 
Cookie | [cbat](Authentication#cookies) | SuperAdministrator role

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>403</li><li>404</li></ul>

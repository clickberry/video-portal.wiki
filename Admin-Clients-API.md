Provides clients management for administrators.

# GET-LIST
Gets list of all clients.

### Request
HTTP | Value | Description
:-- | :-- | :-- 
Method | GET | 
URL | /api/admin/clients{?ODataQueryOptions} | 
Cookie | [cbat](Authentication#cookies) | Roles: Administrator

#### ODataQueryOptions
This API supports [OData query options](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/supporting-odata-query-options).

Param | Type | Description | Validation
:-- | :-- | :-- | :-- 
$top | Int32 | Maximum number of elements to select. | 0 <= value <= 100
$skip | Int32 | Number of elements to skip. | 0 <= value <= Int32.Max
$orderby | String | Sorts the results, e.g. `Name asc`. | {Name\|Created} [asc\|desc]
$inlinecount | String | Tells server to include into the response total number of items by wrapping results into the object of the following format: `{Items: items, Count: count}` | allpages
$filter | String | Filters the results, based on a Boolean condition. e.g., `Name eq 'Alex'`. Conditions can be concatenated with `and` operator. | {Name \| Created \| UserId \| UserName \| ProductType} {eq\|lt\|le\|gt\|ge} *Value* 

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li></ul>
Body | List of [Admin Client](Admin Client DTO)

# GET
Retrieves client by id.

### Request
HTTP | Value | Description
:-- | :-- | :-- 
Method | GET | 
URL | /api/admin/clients/{id} | 
Cookie | [cbat](Authentication#cookies) | Roles: Administrator

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li><li>404</li></ul>
Body | [Admin Client](Admin Client DTO)

# PUT
Changes client by id.

### Request
HTTP | Value | Description
:-- | :-- | :-- 
Method | PUT | 
URL | /api/admin/clients/{id} | 
Cookie | [cbat](Authentication#cookies) | Roles: Administrator
Body | [Admin Client Update](Admin Client Update DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li><li>404</li></ul>
Body | [Admin Client](Admin Client DTO)

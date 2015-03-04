Provides projects management for admins.

# GET
Queries all projects in two formats: `json` and `csv`. For `csv` format use `$format=csv` OData query option or `Accept: text/csv` header.

### Request
HTTP | Value | Description
:-- | :-- | :-- 
Method | GET | 
URL | /api/admin/projects{?ODataQueryOptions} | 
Cookie | [cbat](Authentication#cookies) | Roles: Administrator, SuperAdministrator

#### ODataQueryOptions
This API supports [OData query options](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/supporting-odata-query-options).

Param | Type | Description | Validation
:-- | :-- | :-- | :-- 
$top | Int32 | Maximum number of elements to select. | 0 <= value <= 100
$skip | Int32 | Number of elements to skip. | 0 <= value <= Int32.Max
$orderby | String | Sorts the results, e.g. `Created desc`. | {Name\|Created\|ProductType} [asc\|desc]
$inlinecount | String | Tells server to include into the response total number of items by wrapping results into the object of the following format: `{Items: items, Count: count}` | allpages
$filter | String | Filters the results, based on a Boolean condition. e.g., `Name eq 'My project'`. Conditions can be concatenated with `and` operator. | {Name \| Created \| UserId \| UserName \| ProductType} {eq\|lt\|le\|gt\|ge} *Value* 
$format | String | Defines csv format of the results. Optional parameter. | csv

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>202 (CSV only)</li><li>400</li><li>401</li><li>406</li></ul>
Location | URI for future CSV file (CSV only)
Body | List of [Admin Project](Admin Project DTO)

# DELETE
Deletes specified project from the Online Storage.

### Request
HTTP | Value | Description
:-- | :-- | :-- 
Method | DELETE | 
URL | /api/admin/projects/{id} | 
Cookie | [cbat](Authentication#cookies) | SuperAdministrator role

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>403</li><li>404</li></ul>

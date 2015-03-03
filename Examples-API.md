Provides read only access to the example projects managed by [Examples Manager](Authorization).

# GET
Gets an example videos.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/examples{?ODataQueryOptions}

#### ODataQueryOptions
This API supports [OData query options](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/supporting-odata-query-options).

Param | Type | Description | Validation
:-- | :-- | :-- | :-- 
$top | Int32 | Maximum number of elements to select. | 0 <= value <= 100
$skip | Int32 | Number of elements to skip. | 0 <= value <= 2147483647
$orderby | String | Sorts the results, e.g. `Created desc`. | {Created} [asc\|desc] 

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li></ul>
Body | List of [Example Project](Example Project DTO)

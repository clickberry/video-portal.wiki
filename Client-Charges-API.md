Provides functionality for getting charges history for client company.

# GET-LIST
Gets a client charges history.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/clients/charges{?ODataQueryOptions}
Cookie | [cbat](Authentication#cookies)

#### ODataQueryOptions
This API supports [OData query options](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/supporting-odata-query-options).

Param | Type | Description | Validation
:-- | :-- | :-- | :-- 
$top | Int32 | Maximum number of elements to select. | Int32.MinValue <= value <= Int32.MaxValue
$skip | Int32 | Number of elements to skip. | Int32.MinValue <= value <= Int32.MaxValue
$orderby | String | Sorts the results, e.g. `Date desc`. | {Amount\|Description\|Date} [asc\|desc]

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li><li>403</li><li>404</li></ul>
Body | List of [Balance History Record](Balance History Record DTO)
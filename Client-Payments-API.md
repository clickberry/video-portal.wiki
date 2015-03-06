Provides functionality for making payments and getting payments history for client company.

# POST
Makes a payment for client company. If client's card charge fails, 402 will be returned.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/clients/payments
Content-Type | application/x-www-form-urlencoded
Body | [Client Payment](Client Payment DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>201</li><li>400</li><li>401</li><li>402</li><li>403</li><li>404</li></ul>

# GET-LIST
Gets a client payments history.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/clients/payments{?ODataQueryOptions}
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

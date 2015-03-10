Provides aggregated by url statistics of redirects for client subscription.

# GET-LIST
Queries subscription statistics of redirects.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/clients/subscriptions/{id}/stats{?ODataQueryOptions}
Cookie | [cbat](Authentication#cookies)

#### ODataQueryOptions
This API supports [OData query options](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/supporting-odata-query-options).

Param | Type | Description | Validation
:-- | :-- | :-- | :-- 
$top | Int32 | Maximum number of elements to select. | 0 < value <= 100
$skip | Int32 | Number of elements to skip. | 0 < value <= Int32.MaxValue
$orderby | String | Sorts the results, e.g. `RedirectUrl asc`. | {ProjectId \| RedirectUrl \| Count \| DateFrom \| DateTo} [asc\|desc]
$inlinecount | Tells server to include into the response total number of items by wrapping results into the object of the following format: `{Items: items, Count: count}`. | allpages
$filter | String | Filters the results by one or many properties concatenated by `and` logical operator. | {RedirectUrl \| DateFrom \| DateTo} eq *Value*

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li><li>403</li><li>404</li></ul>
Body | List of [TrackingStatPerUrl](TrackingStatPerUrl DTO)

Provides statistics of redirects grouped by date for subscription or for specific url.

# GET-LIST
Queries statistics for subscription at all or just for specific url grouped by date. [...] means optional query parameters.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/clients/subscriptions/{id}/stats/group/date[?url={url}&ODataQueryOptions]
Cookie | [cbat](Authentication#cookies)

#### ODataQueryOptions
This API supports [OData query options](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/supporting-odata-query-options).

Param | Type | Description | Validation
:-- | :-- | :-- | :-- 
$filter | String | Filters the results by one or many properties concatenated by `and` logical operator. | {Date} {eq\|lt\|le\|gt\|ge} *Value*

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li><li>403</li><li>404</li></ul>
Body | List of [TrackingStatPerDate](TrackingStatPerDate DTO)

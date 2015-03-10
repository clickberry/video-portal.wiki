Provides trends data for a videos.

# GET
Returns a list of weekly trends.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/watch/trends/week{?ODataQueryOptions}

#### ODataQueryOptions
This API supports [OData query options](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/supporting-odata-query-options).

Param | Type | Description | Validation
:-- | :-- | :-- | :-- 
$top | Int32 | Maximum number of elements to select. | 0 < value <= 100
$skip | Int32 | Number of elements to skip. | 0 < value <= Int32.MaxValue
$filter | String | Filters the results, based on a Boolean condition. e.g., `Name eq 'My project'`. Conditions can be concatenated with `and` operator. | <ul><li>Version eq {Int64}</li><li>Generator eq {[ProductId](Products Format)}</li><li>State eq {Uploading\|Encoding\|Ready}</li></ul>


### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li></ul>
Body | List of [Watch Project](Watch Project DTO)

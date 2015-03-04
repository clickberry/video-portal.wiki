Provides read only access to the aggregated project entities.

# GET
Gets a public project from the Online Storage by identifier.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/watch/{id}

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>
Body | [Watch Project](Watch Project DTO)

# GET-LIST
Gets a current user projects from the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/watch{?ODataQueryOptions}
Cookie | [cbat](Authentication#cookies)

#### ODataQueryOptions
This API supports [OData query options](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/supporting-odata-query-options).

Param | Type | Description | Validation
:-- | :-- | :-- | :-- 
$top | Int32 | Maximum number of elements to select. | 0 <= value <= 100
$skip | Int32 | Number of elements to skip. | 0 <= value <= Int32.Max
$orderby | String | Sorts the results, e.g. `Created desc`. | {Name\|Created\|HitsCount} [asc\|desc]
$inlinecount | String | Tells server to include into the response total number of items by wrapping results into the object of the following format: `{Items: items, Count: count}` | allpages
$filter | String | Filters the results, based on a Boolean condition. e.g., `Name eq 'My project'`. Conditions can be concatenated with `and` operator. | <ul><li>{Name \| UserId \| Generator \| ProjectType \| ProjectSubtype \| External/VideoUri} eq *Value*</li><li>Created {eq\|lt\|le\|gt\|ge} *Value*</li><li>HitsCount {eq\|gt\|ge} *Value*</li><li>State eq {Uploading\|Encoding\|Ready}</li></ul> 

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li></ul>
Body | List of [Watch Project](Watch Project DTO)
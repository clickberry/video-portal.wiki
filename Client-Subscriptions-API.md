Provides subscription management functionality for clients.

# POST
Creates new client subscription.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/clients/subscriptions
Content-Type | application/x-www-form-urlencoded
Cookie | [cbat](Authentication#cookies)
Body | [Create Subscription](Create Subscription DTO) 

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>201</li><li>400</li><li>401</li><li>403</li><li>404</li></ul>
Body | [Subscription](Subscription DTO)

# GET
Returns client subscription by id.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/clients/subscriptions/{id}
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>403</li><li>404</li></ul>
Body | [Subscription](Subscription DTO)

# GET-LIST
Returns client subscriptions.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/clients/subscriptions{?ODataQueryOptions}
Cookie | [cbat](Authentication#cookies)

#### ODataQueryOptions
This API supports [OData query options](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/supporting-odata-query-options).

Param | Type | Description | Validation
:-- | :-- | :-- | :-- 
$top | Int32 | Maximum number of elements to select. | 0 < value <= Int32.MaxValue
$skip | Int32 | Number of elements to skip. | 0 < value <= Int32.MaxValue
$orderby | String | Sorts the results, e.g. `Created desc`. | {SiteUrl\|SiteName\|Type\|Created} [asc\|desc]

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li><li>403</li><li>404</li></ul>
Body | List of [Subscription](Subscription DTO)

# PUT
Updates client subscription.

### Request
HTTP | Value
:-- | :--
Method | PUT
URL | /api/clients/subscriptions/{id}
Content-Type | application/x-www-form-urlencoded
Cookie | [cbat](Authentication#cookies)
Body | [Subscription Update](Subscription Update DTO) 

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li><li>403</li><li>404</li></ul>
Body | [Subscription](Subscription DTO)

# DELETE
Removes (actually deactivates) client subscription.

### Request
HTTP | Value
:-- | :--
Method | DELETE
URL | /api/clients/subscriptions/{id}
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>403</li><li>404</li></ul>

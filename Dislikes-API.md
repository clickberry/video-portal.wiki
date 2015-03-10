Provides dislikes functionality for videos.

# POST
Creates new video dislike.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/dislikes/{projectId}
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>403</li><li>404</li></ul>

# GET-VIDEO-DISLIKES
Returns users who dislikes a video.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/dislikes/{projectId}{?ODataQueryOptions}

#### ODataQueryOptions
This API supports [OData query options](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/supporting-odata-query-options).

Param | Type | Description | Validation
:-- | :-- | :-- | :-- 
$top | Int32 | Maximum number of elements to select. | 0 < value <= 100
$skip | Int32 | Number of elements to skip. | 0 < value <= Int32.MaxValue

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>403</li><li>404</li></ul>
Body | List of [User Info](User Info DTO)

# GET-USER-DISLIKES
Returns list of user dislikes.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/dislikes{?ODataQueryOptions}
Cookie | [cbat](Authentication#cookies)

#### ODataQueryOptions
This API supports [OData query options](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/supporting-odata-query-options).

Param | Type | Description | Validation
:-- | :-- | :-- | :-- 
$top | Int32 | Maximum number of elements to select. | 0 < value <= 100
$skip | Int32 | Number of elements to skip. | 0 < value <= Int32.MaxValue

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li></ul>
Body | List of [Watch Project](Watch Project DTO)

# DELETE
Removes video dislike.

### Request
HTTP | Value
:-- | :--
Method | DELETE
URL | /api/dislikes/{projectId}
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>403</li><li>404</li></ul>

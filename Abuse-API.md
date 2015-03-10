Provides abuse reporting functionality for videos.

# POST
Creates new video abuse report.

### Request
HTTP | Value 
:-- | :--
Method | POST | 
URL | /api/abuse/{projectId} | 
Cookie | [cbat](Authentication#cookies) | User role

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>404</li></ul>

# GET
Returns users who report an abuse for video.

### Request
HTTP | Value 
:-- | :--
Method | GET | 
URL | /api/abuse/{projectId}{?ODataQueryOptions} | 

#### ODataQueryOptions
This API supports [OData query options](http://www.asp.net/web-api/overview/odata-support-in-aspnet-web-api/supporting-odata-query-options).

Param | Type | Description | Validation
:-- | :-- | :-- | :-- 
$top | Int32 | Maximum number of elements to select. | 0 < value <= 100
$skip | Int32 | Number of elements to skip. | 

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>404</li></ul>
Body | List of [User Info](User Info DTO) | 
Provides video views counter functionality.

# POST
Increments video views counter.

### Request
HTTP | Value | Description
:-- | :-- | :--
Method | POST | 
URL | /api/views/{projectId} | 
Cookie | [cbat](Authentication#cookies) | Roles: Unauthenticated, User, Client

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>403</li><li>404</li></ul>

# GET-VIEWS
Returns number of video views.

### Request
HTTP | Value 
:-- | :--
Method | GET
URL | /api/views/{projectId}

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>403</li><li>404</li></ul>
Body | Long

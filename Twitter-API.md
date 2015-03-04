Provides ability to communicate with Twitter.

# POST-STATUS
Sends a new twitter status.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/social/twitter/status
Content-Type | application/x-www-form-urlencoded
Cookie | [cbat](Authentication#cookies)
Body | [Twitter Status](Twitter Status DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>403</li><li>429</li><li>502</li></ul>

# GET-PROFILE
Gets an user profile info.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/social/twitter/profile
Cookie | [cbat](Authentication#cookies)
Body | [Twitter Request](Twitter Request DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>429</li><li>502</li></ul>
Body | [Twitter Profile](Twitter Profile DTO)

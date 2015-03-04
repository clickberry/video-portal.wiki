Provides ability to communicate with Facebook.

# EXTEND-TOKEN
Extends a Facebook token.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/social/facebook/extendtoken
Content-Type | application/x-www-form-urlencoded
Cookie | [cbat](Authentication#cookies)
Body | [Facebook Token](Facebook Token DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>502</li></ul>
Body | [Facebook Token](Facebook Token DTO)

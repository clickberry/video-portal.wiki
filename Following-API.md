# GET
Returns users followed by specified user.

### Request

HTTP | Value 
:-- | :--
Method | GET
URL | /api/users/{userId}/following

### Response

HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>404</li></ul>
Body | List of [Follower](Follower DTO) 
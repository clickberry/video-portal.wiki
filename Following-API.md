# Get User Followings
Returns users followed by specified user.

#№# Request

HTTP | Value 
:-- | :--
Method | POST | 
URL | /api/users/{userId}/following |

HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>201</li><li>404</li></ul>
Body | [Follower](Follower DTO) 
# Add User Follower
Follow specified user.

### Request
HTTP | Value 
:-- | :--
Method | POST | 
URL | /api/users/{userId}/followers | 
Cookie | [cbat](Authentication#cookies) | User role

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>404</li></ul>

# Get User Followers
Returns user followers.

### Request
HTTP | Value 
:-- | :--
Method | GET | 
URL | /api/users/{userId}/followers | 
Cookie | [cbat](Authentication#cookies) | User role

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>403</li><li>404</li></ul>
Body | List of [Follower](Follower DTO) objects. | 

# Delete User Follower
Unfollow specified user.

HTTP | Value 
:-- | :--
Method | DELETE | 
URL | /api/users/{userId}/followers | 
Cookie | [cbat](Authentication#cookies) | User role

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>404</li></ul>
Body | List of [Follower](Follower DTO) objects. | 
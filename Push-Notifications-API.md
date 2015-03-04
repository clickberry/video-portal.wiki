Provides ability to send push notifications.

# POST
Sends a new push notification.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/notifications
Content-Type | application/x-www-form-urlencoded
Cookie | [cbat](Authentication#cookies)
Body | [Notification](Notification DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>201</li><li>400</li></ul>
Body | [Notification](Notification DTO)

# GET
Gets a list of sent notifications for a specific project.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/notifications/{id}
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>404</li></ul>
Body | List of [Notification](Notification DTO)

# GET-LIST
Gets list of sent notifications.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/notifications
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>
Body | List of [Notification](Notification DTO)


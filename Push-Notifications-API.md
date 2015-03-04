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


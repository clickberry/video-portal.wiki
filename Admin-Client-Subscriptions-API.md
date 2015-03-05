Provides client's subscription management.

# GET
Gets list of all subscriptions for specified client.

### Request
HTTP | Value | Description
:-- | :-- | :-- 
Method | GET | 
URL | /api/admin/clients/{clientId}/subscriptions | 
Cookie | [cbat](Authentication#cookies) | Roles: Administrator, SuperAdministrator

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li></ul>
Body | List of [Admin Client Subscription](Admin Client Subscription DTO)

# PUT
Changes concrete subscription for specified client.

### Request
HTTP | Value | Description
:-- | :-- | :-- 
Method | PUT | 
URL | /api/admin/clients/{clientId}/ subscriptions/{subscriptionId} | 
Cookie | [cbat](Authentication#cookies) | Roles: Administrator, SuperAdministrator
Body | [Admin Client Subscription Update](Admin Client Subscription Update DTO)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>400</li><li>401</li><li>404</li></ul>
Body | [Admin Client Subscription](Admin Client Subscription DTO)

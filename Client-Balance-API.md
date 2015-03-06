Provides ability to retrieve accumulative client company balance.

# GET
Gets a client company accumulative balance.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/clients/balance
Cookie | [cbat](Authentication#cookies)

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li><li>401</li><li>403</li><li>404</li></ul>
Body | [Balance](Balance DTO)

Provides read only access to the aggregated project entities.

# GET
Gets a public project from the Online Storage by identifier.

### Request
HTTP | Value
:-- | :--
Method | GET
URL | /api/watch/{id}

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>
Body | [Watch Project](Watch Project DTO)

# GET-LIST
Gets a current user projects from the Online Storage.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/watch{?ODataQueryOptions}

### Response
HTTP | Value
:-- | :--
[Status Code](Status-Codes) | <ul><li>200</li></ul>
Body | List of [Watch Project](Watch Project DTO)

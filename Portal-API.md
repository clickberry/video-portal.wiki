# Overview
The following document describes the Portal REST APIs.

# API
REST API is a conceptual part of Portal. General case of Portal REST API is a business layer back-end model served as a repository for user projects, videos, images and other multimedia data types.

API | Address | Description | Ver. | Apps
:-- | :-- | :-- | :-- | :-- 
[Session](Session API) | /api/accounts/<br/>session | Provides account e-mail/password authentication. | 2.0.0 | <ul><li>CIC</li></ul> 
[IP Session](IP Session API) | /api/accounts/<br/>ipsession | Provides account Windows Azure ACS authentication. | 2.0.0 | <ul><li>CIC</li><li>Tagger iOS</li><li>Extensions</li></ul>
[User Profile](User Profile API) | /api/accounts/profile | Provides account profile management. | 2.0.0 | <ul><li>User SPA</li><li>CIC</li><li>Tagger iOS</li><li>Extensions</li></ul>
[Account Emails](Account Emails API) | /api/accounts/emails | Provides account e-mail addresses management. | 2.0.20 | <ul><li>User SPA</li><li>CIC</li><li>Tagger iOS</li><li>Extensions</li></ul>
[Account Recovery](Account Recovery API) | /api/accounts/emails | Provides account password recovery functionality. | 3.2.3 | <ul><li>User SPA</li></ul>
[Social Networks](Social Networks API) | /api/accounts/<br/>networks | Provides a list of available social networks. | 3.2.25 | <ul><li>User SPA</li><li>Client SPA</li></ul> 
[Profile Memberships](Profile Memberships API) | /api/accounts/profile/ memberships | Provides user memberships management. | 3.4.3 | <ul><li>User SPA</li></ul> 
[Projects](Projects API) | /api/projects | Provides projects management facilities. | 2.0.0 | <ul><li>User SPA</li><li>CIC</li><li>Tagger iOS</li><li>Extensions</li></ul> 
[Projects External](Projects External API) | /api/projects/external | Provides ability to create external project in one request | 3.2.0 |  
[Project Video](Project Video API) | /api/projects/{id}/<br/>video | Provides projects video management. | 2.0.9 | <ul><li>CIC</li><li>Tagger iOS</li></ul> 
[Project Avsx](Project Avsx API) | /api/projects/{id}/<br/>avsx | Provides projects avsx management. | 2.0.9 | <ul><li>CIC</li><li>Tagger iOS</li><li>Extensions</li></ul> 
[Project Screenshot](Project Screenshot API) | /api/projects/{id}/ screenshot | Provides projects screenshot management. | 2.0.9 | <ul><li>CIC</li><li>Tagger iOS</li><li>Extensions</li></ul> 
[Project External](Project External API) | /api/projects/{id}/ external | Provides external projects management. | 2.0.22 | <ul><li>Extensions</li></ul> 
[Watch](Watch API) | /api/watch | Provides read only access to the aggregated project entities. | 2.0.14 | <ul><li>User SPA</li><li>Examples SPA</li><li>Tagger iOS</li><li>Extensions</li></ul> 
[Send Email](Send Email API) | /api/email | Provides service for sending emails (tag emails for now) | 2.0.31 | <ul><li>Tagger iOS</li></ul> 
[Examples](Examples API) | /api/examples | Provides read only access to the example projects. | 2.0.22 | <ul><li>Examples SPA</li><li>Tagger iOS</li></ul> 
[Files](Files API) | /api/files | Provides file tasks such as adding, getting, editing and deleting files. | 2.0.0 | <ul><li>CIC</li></ul> 
[Roles](Roles API) | /api/roles | Provides portal user's roles management. | 2.0.32 | <ul><li>Admin SPA</li></ul> 
[Users of Role](Users of Role API) | /api/roles/{id}/users | Provides list of users for concrete role. | 2.0.32 |  
[User Roles](User Roles API) | /api/users/{id}/roles | Provides user roles management. | 2.0.32 | <ul><li>Admin SPA</li></ul> 
[Users](Users API) | /api/users | Provides list of users. | 2.x | <ul><li>Admin SPA</li></ul> 
[Push Notifications](Push Notifications API) | /api/notifications | Provides ability to send push notifications. | 2.0.33 | <ul><li>Examples SPA</li></ul> 
[Twitter](Twitter API) | /api/social/twitter | Provides ability to communicate with Twitter. | 2.1.0 | <ul><li>Extensions</li></ul> 
[Facebook](Facebook API) | /api/social/facebook | Provides ability to communicate with Facebook. |  | <ul><li>Extensions</li></ul> 
[Admin Projects](Admin Projects API) | /api/admin/projects | Provides projects management for admins. | 3.1.0 | <ul><li>Admin SPA</li></ul> 
[Admin Users](Admin Users API) | /api/admin/users | Provides users management for admins. | 3.1.0 | <ul><li>Admin SPA</li></ul> 
[Admin User Projects](Admin User Projects API) | /api/admin/users/<br/>{id}/projects | Provides list of user projects for admins. | 3.1.0 | <ul><li>Admin SPA</li></ul> 
[Admin Clients](Admin Clients API) | /api/admin/clients | Provides clients management for administrators. | 3.2.0 | <ul><li>Admin SPA</li></ul> 
[Admin Client Subscriptions](Admin Client Subscriptions API) | /api/admin/clients/<br/>{id}/subscriptions | Provides client's subscription management. | 3.2.0 | <ul><li>Admin SPA</li></ul> 
[Clients](Clients API) | /api/clients | Provides b2b clients management. | 3.2.0 | <ul><li>Client SPA</li></ul> 
[Client Payments](Client Payments API) | /api/clients/payments | Provides functionality for making payments and getting payments history for client company. | 3.2.0 | <ul><li>Client SPA</li></ul> 
[Client Charges](Client Charges API) | /api/clients/charges | Provides functionality for getting charges history for client company. | 3.2.0 | <ul><li>Client SPA</li></ul> 
[Client Balance](Client Balance API) | /api/clients/balance | Provides ability to retrieve accumulative client company balance. | 3.2.0 | <ul><li>Client SPA</li></ul> 
[Client Balance Details](Client Balance Details API) | /api/clients/balance/ details | Provides ability to retrieve balance details for client company. | 3.2.0 | <ul><li>Client SPA</li></ul> 
[Client Subscriptions](Client Subscriptions API) | /api/clients/<br/>subscriptions | Provides subscription management functionality for clients. | 3.2.0 | <ul><li>Client SPA</li></ul> 
[Client Subscription Statistics](Client Subscription Statistics API) | /api/clients/<br/>subscriptions/{id}/<br/>stats | Provides aggregated by url statistics of redirects for client subscription. | 3.2.0 | <ul><li>Client SPA</li></ul> 
[Client Subscription Url Statistics](Client Subscription Url Statistics API) | /api/clients/<br/>subscriptions/{id}/<br/>stats/url | Provides statistics of redirects for specified url for client subscription. | 3.2.0 | <ul><li>Client SPA</li></ul> 
[Client Subscription Grouped by Date Statistics](Client Subscription Grouped by Date Statistics API) | /api/clients/<br/>subscriptions/{id}/<br/>stats/group/date | Provides statistics of redirects grouped by date for subscription or for specific url. | 3.2.0 | <ul><li>Client SPA</li></ul> 
[Comments](Comments API) | /api/projects/{id}/<br/>comments/{cid} | Provides comments tasks such as adding, getting, editing and deleting comments. | 3.2.0 | <ul><li>User SPA</li></ul> 
[Likes](Likes API) | /api/likes | Provides likes functionality for videos. | 3.3.4 | <ul><li>User SPA</li></ul> 
[Dislikes](Dislikes API) | /api/dislikes | Provides dislikes functionality for videos. | 3.3.18 | <ul><li>User SPA</li></ul> 
[Views](Views API) | /api/views | Provides video views counter functionality. | 3.3.4 | <ul><li>User SPA</li></ul> 
[Trends](Trends API) | /api/watch/trends | Provides trends data for a videos. | 3.3.4 | <ul><li>User SPA</li></ul> 
[Abuse](Abuse API) | /api/abuse | Provides abuse reporting functionality for videos. | 3.3.14 | <ul><li>User SPA</li></ul> 
[Followers](Followers API) | /api/followers | Provide followers functionality for users. | 3.4.x | <ul><li>User SPA</li></ul> 
[Following](Following API)| /api/following | Prove following functionality for users. | 3.4.x | <ul><li>User SPA</li></ul> 

# Override Request Method
If your firewall or client policy does not allow PUT or DELETE methods, then do an HTTP POST and set the method override header as follows:
```
X-HTTP-Method-Override: DELETE
```

# Override User-Agent Header
User-Agent header can be overridden by using `ua` query string parameter:
```
{request_uri}?ua={new_value}
```

# Content Negotiation
Response format can be changed via Accept HTTP header as follows:
```
Accept: application/json
```
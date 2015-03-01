# Overview
The following document describes the ASP.NET Portal REST API.

# API
REST API is a conceptual part of Portal. General case of Portal REST API is a business layer back-end model served as a repository for user projects, videos, images and other multimedia data types.

API | Address | Description | Ver. | Apps
:-- | :-- | :-- | :-- | :-- 
Session | /api/accounts/session | Provides account e-mail/password authentication. | 2.0.0 | <ul><li>CIC</li></ul> 
IP Session | /api/accounts/ ipsession | Provides account Windows Azure ACS authentication. | 2.0.0 | <ul><li>CIC</li><li>Tagger iOS</li><li>Extensions</li></ul>
User Profile | /api/accounts/profile | Provides account profile management. | 2.0.0 | <ul><li>User SPA</li><li>CIC</li><li>Tagger iOS</li><li>Extensions</li></ul>
Account Emails | /api/accounts/emails | Provides account e-mail addresses management. | 2.0.20 | <ul><li>User SPA</li><li>CIC</li><li>Tagger iOS</li><li>Extensions</li></ul>
Account Recovery | /api/accounts/emails | Provides account password recovery functionality. | 3.2.3 | <ul><li>User SPA</li></ul>
Social Networks | /api/accounts/ networks | Provides a list of available social networks. | 3.2.25 | <ul><li>User SPA</li><li>Client SPA</li></ul> 
Profile Memberships | /api/accounts/profile/ memberships | Provides user memberships management. | 3.4.3 | <ul><li>User SPA</li></ul> 
Projects | /api/projects | Provides projects management facilities. | 2.0.0 | <ul><li>User SPA</li><li>CIC</li><li>Tagger iOS</li><li>Extensions</li></ul> 
Projects External | /api/projects/external | Provides ability to create external project in one request | 3.2.0 |  
Project Video | /api/projects/{id}/video | Provides projects video management. | 2.0.9 | <ul><li>CIC</li><li>Tagger iOS</li></ul> 
Project Avsx | /api/projects/{id}/avsx | Provides projects avsx management. | 2.0.9 | <ul><li>CIC</li><li>Tagger iOS</li><li>Extensions</li></ul> 
Project Screenshot | /api/projects/{id}/ screenshot | Provides projects screenshot management. | 2.0.9 | <ul><li>CIC</li><li>Tagger iOS</li><li>Extensions</li></ul> 
Project External | /api/projects/{id}/ external | Provides external projects management. | 2.0.22 | <ul><li>Extensions</li></ul> 
Watch | /api/watch | Provides read only access to the aggregated project entities. | 2.0.14 | <ul><li>User SPA</li><li>Examples SPA</li><li>Tagger iOS</li><li>Extensions</li></ul> 
Send Email | /api/email | Provides service for sending emails (tag emails for now) | 2.0.31 | <ul><li>Tagger iOS</li></ul> 
Examples | /api/examples | Provides read only access to the example projects. | 2.0.22 | <ul><li>Examples SPA</li><li>Tagger iOS</li></ul> 
Files | /api/files | Provides file tasks such as adding, getting, editing and deleting files. | 2.0.0 | <ul><li>CIC</li></ul> 
Roles | /api/roles | Provides portal user's roles management. | 2.0.32 | <ul><li>Admin SPA</li></ul> 
Users of Role | /api/roles/{id}/users | Provides list of users for concrete role. | 2.0.32 |  
User Roles | /api/users/{id}/roles | Provides user roles management. | 2.0.32 | <ul><li>Admin SPA</li></ul> 
Users | /api/users | Provides list of users. | 2.x | <ul><li>Admin SPA</li></ul> 


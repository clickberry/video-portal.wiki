# Overview
This is Portal Analytic documentation section.

* [Portal Statistics](#portal-statistics)
* [Portal Reporting](portal-reporting)

References:
* [Web analytics](http://en.wikipedia.org/wiki/Web_analytics)
* [Google Data APIs (GData)](http://code.google.com/p/google-gdata/)

# Portal Statistics
This is the standard statistics output form for ASP.NET Portal Statistics web page.

## Watching
Add the record when user `/video/{id}`, `/embed/{id}` or `/api/watch/{id}` successful execute.

Name | Type | Description 
:-- | :-- | :-- 
Tick | String | <ul><li>{tick}_{guid}</li><li>tick - [(31.12.9999 23:59:59.9999999) - current time] in 100-nanosecond ticks</li><li>guid - GUID</li></ul> 
EventId | String | `Obsolete`. Id for relation with HttpMessage(GUID). 
ProjectId | String | Project Id (GUID). 
UserId | String | User Id (GUID). 
AnonymousId | String | Anonymous Id (GUID). 
IsAuthenticated | Bool | Determines whether the user is authenticated. 
DateTime | DateTime | Date time of created record.
UrlReferrer | String | Url referrer.

## User Registration
Add the record when user successfully registered through `/account/login`, `api/accounts/ipsession` or `/api/accounts/profile`.

Name | Type | Description 
:-- | :-- | :-- 
Tick | String | <ul><li>{tick}_{guid}</li><li>tick - [(31.12.9999 23:59:59.9999999) - current time] in 100-nanosecond ticks</li><li>guid - GUID</li></ul> 
EventId | String | `Obsolete`. Id for relation with HttpMessage(GUID). 
UserId | String | User Id (GUID). 
ProductName | String | Product name. 
IdentityProvider | String | Identity provider.
UserName | String | User name.
Email | String | Email address.
DateTime | DateTime | Date time of created record.

## User Login
Add the record when user successfully login through `/index`, `/account/login`, `api/accounts/ipsession`, `/api/accounts/profile` or `api/accounts/session`.

Name | Type | Description 
:-- | :-- | :-- 
Tick | String | <ul><li>{tick}_{guid}</li><li>tick - [(31.12.9999 23:59:59.9999999) - current time] in 100-nanosecond ticks</li><li>guid - GUID</li></ul> 
EventId | String | `Obsolete`. Id for relation with HttpMessage(GUID). 
UserId | String | User Id (GUID).
ProductName | String | Product name. 
IdentityProvider | String | Identity provider. 
UserName | String | User name. 
Email | String | Email address. 
DateTime | DateTime | Date time of created record. 



# Portal Reporting
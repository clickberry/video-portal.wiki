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

## Project Uploading
Add the record when project successfully created through `/api/projects`.

Name | Type | Description 
:-- | :-- | :-- 
Tick | String | <ul><li>{tick}_{guid}</li><li>tick - [(31.12.9999 23:59:59.9999999) - current time] in 100-nanosecond ticks</li><li>guid - GUID</li></ul> 
EventId | String | `Obsolete`. Id for relation with HttpMessage(GUID). 
UserId | String | User Id (GUID). 
ProjectId | String | Project Id (GUID). 
ProductName | String | Product name. 
DateTime | DateTime | Date time of created record. 
IdentityProvider | String | Identity provider. 
ProductVersion | String | Client version. 
ProjectType | Int | Project type. 
TagType | Int | Project subtype. 
ProjectName | String | Project name. 

## Project Deletion
Add the record when project successfully deleted through `/api/projects/{id}`

Name | Type | Description 
:-- | :-- | :-- 
Tick | String | <ul><li>{tick}_{guid}</li><li>tick - [(31.12.9999 23:59:59.9999999) - current time] in 100-nanosecond ticks</li><li>guid - GUID</li></ul> 
EventId | String | `Obsolete`. Id for relation with HttpMessage(GUID). 
UserId | String | User Id (GUID). 
ProjectId | String | Project Id (GUID). 
ProductName | String | Product name. 
DateTime | DateTime | Date time of created record.

## Project State
Add the record when add project through `/api/projects` or upload video through `/api/projects/{id}/video/file` or upload avsx through `/api/projects/{id}/avsx` or upoload screenshot through `/api/projects/{id}/screenshot`.

Name | Type | Description 
:-- | :-- | :-- 
ProjectId | String | Project Id (GUID). 
Type | String | Type of action (project, video, avsx, screenshot). 
Producer | String | Only for project action. 


# Portal Reporting
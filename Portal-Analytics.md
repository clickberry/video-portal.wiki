# Overview
This is Portal Analytic documentation section.

* [Portal Statistics](#portal-statistics)
* [Portal Reporting](#portal-reporting)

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
This is Portal .NET Reporting documentation section.

Reporting is a time scheduled analytics with predefined parameters sent to specified e-mail list.

Currently Portal .NET doesn't send any reports.

It only provides data access to its local statistics for external reporting.

## Reporting
Every day in *01:01 UTC* starts a generating *StandardReport* for previous days.

Report receiving occurs through GET HttpRequest to `/api/standardreport` it is return JSON (application/json) with report.

## Standard Report Data
Consists of aggregate [Report](#report) data for a certain interval (1, 7, 30, All).

GET to `/api/standardreport?start=<startDateTime>&end=<endDateTime>`

*Example*: [https://clickberry.tv/api/standardreport?start=2013-08-10&end=2013-08-19](https://clickberry.tv/api/standardreport?start=2013-08-10&end=2013-08-19)

Param Name | Type | Description 
:-- | :-- | :-- 
startDateTime | DateTime | Starting date for Report list. 
endDateTime | DateTime | Ending date for Report list. 

## ReportInterval

Param Name | Type | Description 
:-- | :-- | :-- 
Start | DateTime | Starting interval of aggregation. 
endDateTime | DateTime | Ending interval of aggregation. 

## Report
Param Name | Type | Description 
:-- | :-- | :-- 
Interval | [ReportInterval](#reportinterval) | Starting and Ending of aggregation. 
AllRegistrations | Long | Quantity of all registrations. 
EmailRegistrations | Long | Quantity of all registrations via E-mail. 
FacebookRegistrations | Long | Quantity of all registrations via Facebook. 
GoogleRegistrations | Long | Quantity of all registrations via Google. 
WindowsLiveRegistrations | Long | Quantity of all registrations via WindowsLive. 
YahooRegistrations | Long | Quantity of all registrations via Yahoo. 
TwitterRegistrations | Long | Quantity of all registrations via Twitter. 
VkRegistration | Long | Quantity of all registrations via Vk. 
CicIPadRegistrations | Long | Quantity of users registered via CIC iPad. 
CicPcRegistrations | Long | Quantity of users registered via CIC Pc. 
CicMacRegistrations | Long | Quantity of users registered via CIC Mac. 
TaggerIPhoneRegistrations | Long | Quantity of users registered via Tagger. 
ImageShackRegistrations | Long | Quantity of users registered via Youtube Extension. 
TaggerAndroidRegistrations | Long | Quantity of users registered via Tagger Android. 
StandaloneRegistrations | Long | Quantity of users registered via Standalone Extension. 
PlayerRegistrations | Long | Quantity of users registered via Player Extension. 
DailyMotionRegistrations | Long | Quantity of users registered via Daily Motion Extension. 
JwPlayerRegistrations | Long | Quantity of users registered via JW Player Extension. 
BrowserRegistrations | Long | Quantity of users registered via Browser. 
OtherRegistrations | Long | Quantity of users registered via other products. 
CicIPadSuccessfulUploads | Long | Quantity of project uploadings started on CIC iPad. 
CicMacSuccessfulUploads | Long | Quantity of project uploadings started on CIC Mac. 
CicPcSuccessfulUploads | Long | Quantity of project uploadings started on CIC Pc. 
TaggerIPhoneSuccessfulUpload | Long | Quantity of project uploadings started on Tagger IPhone. 
ImageShackSuccessfulUploads | Long | Quantity of project uploadings started on Youtube Extension. 
TaggerAndroidSuccessfulUploads | Long | Quantity of project uploadings started on Tagger Android. 
StandaloneSuccessfulUploads | Long | Quantity of project uploadings started on Standalone Extension. 
PlayerSuccessfulUploads | Long | Quantity of project uploadings started on Player Extension. 
DailyMotionSuccessfulUploads | Long | Quantity of project uploadings started on Daily Motion Extension. 
JwPlayerSuccessfulUpload | Long | Quantity of project uploadings started on JW Player Extension. 
CicIPadDeletions | Long | Quantity of CIC iPad project deletions. 
CicMacDeletions | Long | Quantity of CIC Mac project deletions. 
CicPcDeletions | Long | Quantity of CIC Pc project deletions. 
TaggerIPhoneDeletions | Long | Quantity of Tagger IPone project deletions. 
ImageShackDeletions | Long | Quantity of Youtube Extension project deletions. 
TaggerAndroidDeletions | Long | Quantity of Tagger Android project deletions. 
StandaloneDeletions | Long | Quantity of Standalone Extension project deletions. 
PlayerDeletions | Long | Quantity of Player Extension project deletions. 
DailyMotionDeletions | Long | Quantity of  Daily Motion Extension project deletions. 
JwPlayerDeletions | Long | Quantity of  JW Player Extension project deletions. 
CicIPadUploadCancels | Long | Quantity of CIC iPad project upload cancellations. 
CicMacUploadCancels | Long | Quantity of CIC Mac project upload cancellations. 
CicPcUploadCancels | Long | Quantity of CIC Pc project upload cancellations. 
TaggerIPhoneUploadCancels | Long | Quantity of Tagger IPhone project upload cancellations. 
ImageShackUploadCancels | Long | Quantity of Youtube Extension project upload cancellations. 
TaggerAndroidCancels | Long | Quantity of Tagger Android project upload cancellations. 
StandaloneCancels | Long | Quantity of Standalone Extension project upload cancellations. 
PlayerCancels | Long | Quantity of Player Extension project upload cancellations. 
DailyMotionCancels | Long | Quantity of Daily Motion Extension project upload cancellations. 
JwPlayerUploadCancels | Long | Quantity of JW Player Extension project upload cancellations. 
TotalViews | Long | Quantity of opened project links. 
EmbeddedViews | Long | Quantity of opened embedded project links. 

## Reporting periods
| Param Name | Type | Description |
| :-- | :-- | :-- |
| DateTime | DateTime | Day (without hours, minutes and seconds), on which is generated StandardReport |
| LastDay | Report | Filled report for last day |
| LastWeek | Report | Filled report for last 7 days |
| LastMonth | Report | Filled report for last 30 days |
| AllDays | Report | Filled report for all last days |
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
EventId | String | Id for relation with HttpMessage(GUID) 


# Portal Reporting
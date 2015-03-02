# Overview
Link Tracker service provides URL Shortener for links on portal projects and tracking service for collecting navigation statistics.

It also includes Billing statistics aggregation background service which changes clients balance according to tariff.

* [Billing Synchronization](#billing-synchronization)
* [Link Tracker Api](#link-tracker-api)
* [Link Tracker Ignore List](#link-tracker-ignore-list)
* [Link Tracker Settings](#link-tracker-settings)
* [Link Tracking Diagram](#link-tracking-diagram)

# Billing Synchronization
Every minute (`SyncInterval` setting in [Link Tracker Settings](#link-tracker-settings)) billing synchronization service (LinkTracker.BillingSync worker role of the LinkTracker cloud service) updates client's company balance according to company subscriptions data.

## Settings
`SubscriptionPlans` setting in [Link Tracker Settings](#link-tracker-settings) is responsible for billing plans configuration:
* It is a JSON object of the following structure: `{ type: options, ... }`, where **type** is an integer representation of [subscription types](Subscription Type Enum).
* `options` is a JSON object of the following structure: 
```
{ syncPeriodMs: Int64, cyclePeriodMs: Int64, clickRates: clickRatesOptions }
```
* `clickRatesOptions` is a JSON object of the following structure: 
```
{ count1: price1, count2: price2, count3: price3, ... }
```
where price(N) is a price (in USD cents) for 1 click for those clicks which are in the range from price(N) to price(N+1). For example: `{ 0: 0, 10000: 0.1 }` means $0.0 for first 10000 clicks, and $0.001 for 10001st click and all next clicks.
* `syncPeriodMS` - period in ms to sync balance for subscription type.
* `cyclePeriodMs` - period in ms to reset clicks counter for click rates calculation (e.g., new free clicks each 30 days).

## Algorithm
* Not earlier than each `SyncInterval` milliseconds *LinkTracker.BillingSync* worker role of the *LinkTracker* cloud service gets all client companies and tries to make a synchronization for each company subscription.
* If subsciption is of type **Free**, it is skipped.
* If subscription's last sync date is less than `syncPeriodMs` setting, it is skipped.
* Retrieves number of clicks since last sync date and calculates client's company charges according to progressive click rates defined in `clickRatesOptions`. For each synchronization for one subscription can be created several charges for differrent ranges in `clickRatesOptions` setting.
* Not earlier than each `cyclePeriodMs` (e.g. each 30 days) subscription state is reseted to initial value: clicks counter reseted and `HasTrialClicks` flag is setted to *True* to enable trial clicks for new billing cycle independent of balance value (currently used for **Basic** plan).
* If number of trial clicks (clicks with $0.0 price) exceeded a count in `clickRatesOptions` setting, `HasTrialClicks` flag setted to *False* to disable redirects to client's site if client's balance is <= 0 (currently used for **Basic** plan).

# Link Tracker Api
The following document describes the Link Tracker REST API.

API | Address | Description | Ver. | Apps
:--- | :--- | :--- | :--- | :--- 
URL Shortener | / | Provides functionality for creating short URL aliases for videos in client subscription and track user redirects. | 3.2.0 | <ul><li>Extensions</li></ul> 

## Content Negotiation
Response format can be changed via Accept HTTP header as follows:
```
Accept: application/json
Accept: application/xml
```

# Link Tracker Ignore List
To prevent bots "clicks" accounting we should filter their user agent strings.

Following User-Agent requests are ignored:
* facebookexternalhit (Facebook)
* http://www.facebook.com/externalhit_uatext.php (Facebook)
* Twitterbot (Twritter)
* Yahoo! Slurp (Yahoo, comes after link shared on Twitter)
* http://help.yahoo.com/help/us/ysearch/slurp (Yahoo, comes after link shared on Twitter)

# Link Tracker Settings
Link Tracker service configuration settings.

## Front-end
There are currently no settings.

## Middle-end

Key | Value | Description | Example
:--- | :--- | :--- | :--- 
SubscriptionPlans | JSON | Configures billing plans in the billing synchronization service. | `{ 0: { syncPeriodMs: 0, cyclePeriodMs: 0, clickRates: { 0: 0 } }, 1: { syncPeriodMs: 60000, cyclePeriodMs: 2592000000, clickRates: { 0: 0, 10000: 0.1 } }, 2: { syncPeriodMs: 2592000000, cyclePeriodMs: 2592000000, clickRates: { 0: 0, 100000: 0.05, 1000000: 0.01 } }, 3: { syncPeriodMs: 2592000000, cyclePeriodMs: 2592000000, clickRates: { 0: 0, 100000: 0.05, 1000000: 0.01 } } }` <ul><li>`syncPeriodMs` - period in ms to sync balance for subscription type</li><li>`cyclePeriodMs` - period in ms to reset clicks counter for click rates calculation (e.g., new free clicks package each 30 days)</li><li>`clickRates` - price per click in USD cents</li></ul> 
SyncInterval | Int | Defines daemon synchronization interval in milliseconds. | 60000

# Link Tracking Diagram
Current section describes navigation process by link.

## Sequence Diagram
![](../blob/master/wiki/images/link-tracker/sequence-diagram.png?raw=true)

## Algorithm
* If link belongs to **Free** plan, user is redirected to Clickberry Portal video page.
* If link belongs to **Basic** plan, user is redirected to client's site if one of the following conditions is true (otherwise to Clickberry Portal):
    * `IsManuallyEnabled` flag is enabled in subscription.
    * Subscription has trial clicks (automatically updated `HasTrialClicks` flag is enabled). This may occur if new cycle period started and subscription type has configured for trial clicks (see [Billing Synchronization](#billing-synchronization)).
    * Company balance is positive.
* **Pro** and **Custom** plans always redirects to client's sites.

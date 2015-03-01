Name | Type | Req. | Res. | Description | Validations
:-- | :-- | :-- | :-- | :-- | :-- 
Id | String | N/A | + | Gets an identifier. | 
SiteHostname | Hostname | N/A | + | Gets a site hostname. | <ul><li>Satisfying the following expression ^(([a-zA-Z0-9]|[a-zA-Z0-9][a-zA-Z0-9\-]*[a-zA-Z0-9])\.)*([A-Za-z0-9]|[A-Za-z0-9][A-Za-z0-9\-]*[A-Za-z0-9])$</li></ul> 
SiteName | String | N/A | + | Gets a site user-friendly name. | <ul><li>0 < Length <= 100</li></ul> 
Type | SubscriptionType | N/A | + | Gets a subscription type. | <ul><li>Valid [subscription type](Subscription Type Enum) value</li></ul> 
Created | DateTime | N/A | + | Gets a subscription creation date and time. | 
GoogleAnalyticsId | String | N/A | + | Gets a Google Analytics counter identifier. | <ul><li>0 < Length <= 64</li></ul> 
State | Int32 | N/A | + | Subscription state integer value. | <ul><li>Valid [resource state](Resource State Enum) value</li></ul> 

# Overview
Current section contains definitions and example values for application settings for each of the Portal roles: Back-end, Middle-end, Front-end.

* [Common](#common)
* [Front-end](#front-end)
* [Middle-end](#middle-end)
* [Back-end](#back-end)

# Common
General settings for all the roles.

| Key | Values | Description | Example |
|:---|:---|:---|:---|
| DataConnectionString | [Azure Storage Connection String](http://msdn.microsoft.com/en-us/library/windowsazure/ee758697.aspx) | Defines address of the role persistence | DefaultEndpointsProtocol=https;AccountName={account};AccountKey={key} |
| DiagnosticsConnectionString | [Azure Storage Connection String](http://msdn.microsoft.com/en-us/library/windowsazure/ee758697.aspx) | Defines address of the role diagnostics | DefaultEndpointsProtocol=https;AccountName={account};AccountKey={key} |
| MongoConnectionString | Mongo Connection String | Defines mongofb connection string | mongodb://localhost/clickberry |
| PortalUri | [URI](http://en.wikipedia.org/wiki/Uniform_resource_identifier) | Defines the base portal URI | https://qa.clickberry.tv |
| JiraIssueCollectorUri | [URI](http://en.wikipedia.org/wiki/Uniform_resource_identifier) | Defines the JIRA Issue collector URI | https://clickberry.atlassian.net/rest/collectors/1.0/template/custom/35752596 |

# Front-end
Front-end specific settings.

| Key | Values | Description | Example |
|:---|:---|:---|:---|
| DefaultAdministrator | Semicolon separated strings | Defines default administrator:Portal URI;e-mail;password | qa.clickberry.tv;admin@clickberry.com;clickpassword |
| DefaultMaxUserCapacity | Long values | Defines default maximum user storage space in bytes | 1073741824 |
| CdnUri | Domain name | Defines Azure Hosted Service CDN endpoint address | az414175.vo.msecnd.net |
| ExtensionUri | URI | Defines extension location | //clickcdn.blob.core.windows.net/extension/1.5.7/ |
| PlayerUrl | URI | Defines Clickberry player base address | //az411958.vo.msecnd.net/cbplayer/2.0.15/ |
| YoutubePlayerUrl | URI | Defines flash extension location | //az411958.vo.msecnd.net/extensions/youtube/1.5.11/ |
| YouTubeHtml5PlayerUrl | URI | Defines html5 extension location | //az411958.vo.msecnd.net/extensions/html-extension/0.54/ |
| DailymotionPlayerUrl | URI | Defines flash extension location | //az411958.vo.msecnd.net/extensions/dailymotion/1.5.11/ |
| JwFlashPlayerUri | URI | Defines extension location | //az411958.vo.msecnd.net/extensions/jwplayer/2.20.0.5/ |
| StorageReadOnly | Boolean | Defines whether persistence works in the read-only mode | false |
| TwitterConsumerKey | String | Defines Twitter application's consumer key | ххх |
| TwitterConsumerSecret | String | Defines Twitter application's consumer secret | xxx |
| FacebookApplicationId | String | Defines Facebook application identifier | xxx |
| FacebookApplicationSecret | String | Defines Facebook application secret | xxx |
| VkApplicationId | String | Defines VK application identifier | xxx |
| VkApplicationSecret | String | Defines VKapplication secret | xxx |
| OkApplicationId | String | Defines Odnoklassniki application identifier | xxx |
| OkApplicationSecret | String | DefinesOdnoklassnikiapplication identifier | xxx |
| OkApplicationPublic | String | DefinesOdnoklassnikiapplication identifier | xxx |
| GoogleAnalyticsId | String | Defines Google Analytics Identifier for HTML pages | xxx |
| AcsNamespace | URI | Defines Access Control Service namespace | clickberry |
| PushServiceNamespace | String | Defines push notification service namespace. | clickberry |
| PushServiceHubname | String | Defines push notification service hubname. | tagger |
| PushServiceSAS | String | Defines push notification full access SAS. | xxx |
| EmailNotifications | Boolean | Defines whether send email notification. | true / false |
| EmailAddressAlerts | E-mail | Defines sender e-mail address for alerts (payment notifications, password recovery, client activation) |   |
| EmailAddressInfo | E-mail | Defines sender e-mail address for information messages (project creation, user registration) |   |
| EmailAddressAbuse | E-mail | Defines e-mail address for abuse reports from users |   |
| EmailAddressSupport | E-mail | Defines support e-mail address for incoming messages |   |
| NotificationHubConnectionString | String | Gets or sets the connection string to the Windows Azure Service Hub Notification Hub for PUSH services like APNS and GCM. | xxx |
| NotificationHubName | String | Gets or sets the name of the Notification Hub name. | tagger |
| ShowReshareButtons | Boolean | Defines whether reshare buttons should be placed on the video page | true / false |
| PortalUIPackageUri | String | Defines uri to Zip package containing static resources to deploy into Portal front-end | https://server/packages/UIPortal.zip |
| FacebookRegistrationMessage | JSON | Defines Facebook registration message | `{"caption": "", "message": "Just joined Clickberry", "name": "Hey, I just started using \"VideoSnaps for YouTube\"", "description": "", "picture": "https://az411958.vo.msecnd.net/addon/std/v2.3.3/img/398x209.png", "link": "http://clickberry.com/"}` |
| StripeApiKey | String | Defines Stripe api key. | xxx |
| StripePublicKey | String | Defines Stripe api public key. | xxx |
| SegmentioSecret | String | DefinesSegment.iosecret. | xxx |
| AccountSetPasswordPath | String | Defines portal path which will be sent in password recovery email. | /#/account/recovery/set-password |
| SocialWelcomeMessages | Boolean | Defines whether to post welcome messages to social networks. | true / false |
| FrontPageBanners | JSON | Defines font page banners for slider widget. | `{"//click.blob.core.windows.net/$root/chrome.jpg": "http://clickberry.com/dwnldExt/"}` |
| VideoViewBanner | HTML | Defines an HTML markup for video playback banner. | `<iframe id='aa33fbfd' name='aa33fbfd' src='//ad.clickberry.tv/www/delivery/afr.php?zoneid=11&amp;cb=INSERT_RANDOM_NUMBER_HERE' frameborder='0' scrolling='no' width='640' height='90'><a href='//ad.clickberry.tv/www/delivery/ck.php?n=aa2b1b39&amp;cb=INSERT_RANDOM_NUMBER_HERE' target='_blank'><img src='//ad.clickberry.tv/www/delivery/avw.php?zoneid=11&amp;cb=INSERT_RANDOM_NUMBER_HERE&amp;n=aa2b1b39' border='0' alt='' /></a></iframe>` |
| ContentBannerLeft | HTML | Defines an HTML markup for banners to display to the left of the content pages (Editor's pick, Trends). | `<iframe id='a670f22a' name='a670f22a' src='//ad.clickberry.tv/www/delivery/afr.php?zoneid=9&amp;cb=INSERT_RANDOM_NUMBER_HERE' frameborder='0' scrolling='no' width='160' height='600'><a href='//ad.clickberry.tv/www/delivery/ck.php?n=ac3c7e0c&amp;cb=INSERT_RANDOM_NUMBER_HERE' target='_blank'><img src='//ad.clickberry.tv/www/delivery/avw.php?zoneid=9&amp;cb=INSERT_RANDOM_NUMBER_HERE&amp;n=ac3c7e0c' border='0' alt='' /></a></iframe>` | 
| ContentBannerRight | HTML | Defines an HTML markup for banners to display to the right of the content pages (Editor's pick, Trends). | `<iframe id='a670f22a' name='a670f22a' src='//ad.clickberry.tv/www/delivery/afr.php?zoneid=9&amp;cb=INSERT_RANDOM_NUMBER_HERE' frameborder='0' scrolling='no' width='160' height='600'><a href='//ad.clickberry.tv/www/delivery/ck.php?n=ac3c7e0c&amp;cb=INSERT_RANDOM_NUMBER_HERE' target='_blank'><img src='//ad.clickberry.tv/www/delivery/avw.php?zoneid=9&amp;cb=INSERT_RANDOM_NUMBER_HERE&amp;n=ac3c7e0c' border='0' alt='' /></a></iframe>` | 
| DefaultAvatarUri | URI | Defines an URI for default avatar image. | http://az493481.vo.msecnd.net/clickberry-avatar.png | 
| DownloadLinks | JSON | Defines a list of download URLs. | `{ "cicPc": "https://clickcdn.blob.core.windows.net/download/cic-pc.exe",  "addonChrome":"https://chrome.google.com/webstore/detail/videosnaps-by-clickberry/bappajfeffnkaofoilgobofmgalfmibc", "addonFirefox":"https://addons.mozilla.org/en-US/firefox/addon/clickberry" }` | 

# Middle-end
Middle-end specific settings.

| Key | Values | Description | Example |
|:---|:---|:---|:---|
| BackendName | [Azure Storage Connection String](http://msdn.microsoft.com/en-us/library/windowsazure/ee758697.aspx) | Defines address of the role persistence | Backend |
| BackendKey | [Long values](http://msdn.microsoft.com/en-us/library/ctetwysk(v=vs.110).aspx) | Defines default maximum user storage space in bytes |   |
| BackendCookie | [Azure Storage Connection String](http://msdn.microsoft.com/en-us/library/windowsazure/ee758697.aspx) | Defines address of the role diagnostics | cbat |
| MongoAutomigrationEnabled | Boolean | Defines whether mongodb migrations will be automatically executed. | true |

# Back-end
Back-end specific settings.

| Key | Values | Description | Example |
|:---|:---|:---|:---|
| AuthenticationCookieName | String | Defines auth cookie name | cbat |
| AuthenticationCookieValue | String | Defines auth cookie value |   |
| BaseUrl | [URI](http://en.wikipedia.org/wiki/Uniform_resource_identifier) | Defines middle-end URL address | https://qa.clickberry.tv:8080 |
| Period | Integer | Watch dog period in ms. |   |
| FfmpegVersion | Version | Back-end version | 1.0.0 |
| TaskTypes | String | Accepted task types | task/video, task/screenshot |
| BackendId | String | Defines back-end user id | 00000000-0000-0000-0000-000000000003 |
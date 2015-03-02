# Overview
This document contains list of portal pages and available actions.

* [Sitemap](#sitemap)
* [Service Pages](#service-pages)
* [Administrator Pages](#administrator-pages)
* [Account Actions](#account-actions)

# Sitemap
Page | Auth | Role | Content | Actions | Address 
:-- | :-- | :-- | :-- | :-- | :-- 
Front Page | No |  | <ul><li>Authentication block</li></ul> | <ul><li>Authentication</li><li>Restore password</li></ul> | / 
Welcome Page | Yes |  | <ul><li>List of videos</li><li>Filter block</li><li>Storage space</li></ul> | <ul><li>Filter videos by name</li><li>Order by name / date</li></ul> | /
Restore Password | No |  | <ul><li>Email</li></ul> | <ul><li>Send e-mail with a confirmation link</li></ul> | /account/recovery
Recovery Mail Sent | No |  | <ul><li>Email text</li></ul> |  | /account/emailsend 
Change password | No |  | <ul><li>New password</li><li>Confirmation</li></ul> | <ul><li>Change password</li></ul> | /account/setpassword/?e={id1}&i={id2}
Set New Password | No |  | <ul><li>New password</li><li>Confirmation</li></ul> | <ul><li>Set new password</li></ul> | /account/setpassword/?code={code} 
Password Changed | No |  | <ul><li>Success message</li></ul> | <ul><li>Redirect on index</li></ul> | /
Invalid Code | No |  | <ul><li>Invalid code text</li></ul> |  | 
Authentication via ACS | No |  | <ul><li>Redirect to the Welcome page</li></ul> |  | /account/iplogin 
User Profile | Yes |  | <ul><li>Personal information</li><li>List of e-mails</li><li>Change password block</li><li>Storage utilization</li></ul> | <ul><li>Change personal information</li><li>Manage e-mails</li><li>Change password</li></ul> | /profile
My Videos | Yes |  | <ul><li>List of videos</li><li>Filter block</li><li>Pagination</li></ul> | <ul><li>Filter videos by name</li><li>Order by name / date</li></ul> | /video 
Public Video Page | No |  | <ul><li>Title & description</li><li>nteractive video</li></ul> | <ul><li>Share</li></ul> | /video/{id}
Private Video Page | Yes |  | <ul><li>Title & description</li><li>Interactive video</li></ul> | <ul><li>Modify project data</li></ul> | /video/{id} 
Embed Video | No |  | <ul><li>Interactive video</li></ul> |  | /embed/{id} 
Statistics | Yes |  | <ul><li>Statistics summary</li><li>Charts</li><li>Tables</li><li>Filters</li></ul> | <ul><li>Filter data</li><li>Export data</li></ul> | /stats 
License Agreement | No |  | <ul><li>Agreement</li></ul> |  | /agreement 
All Videos | Yes | Administrator | <ul><li>List of videos</li></ul> | <ul><li>Watch video</li><li>Delete video</li><li>View user videos</li><li>Find video by name</li></ul> | /admin/videos 
All Users | Yes | Administrator | <ul><li>List of users</li></ul> | <ul><li>Find user by name</li><li>Delete user</li><li>Change user password</li><li>Watch user videos</li></ul> | /admin/users 
User Videos | Yes | Administrator | <ul><li>List of user videos</li></ul> | <ul><li>Watch video</li><li>Delete video</li><li>Find video by name</li></ul> | /admin/uservideos?id={user_id}

# Service Pages

## Cookie-based Authentication
Client applications can provide authentication on the Portal pages by using next request:
```
GET /account/authorize/?returnUrl={returnUrl}&data={data}
```

where:
* `returnUrl` - contains relative URI of the Portal page;
* `data` - contains *cbat* Header's cookie value.

## Custom Open Graph Tags
Portal Video pages contain Open Graph Tags that provide metadata for project. Below enumerated default Open Graph tags:
* `og:title` - value is equal to project name
* `og:description` - value is equal to project description
* `og:image` - link to the project's video screenshot.

Values of Open Graph tags can be overridden by using next request:
```
GET /video/{id}/?title={title}&description={description}&image={image}
```

where:
* `title` - is a new value of og:title metatag;
* `description` - is a new value of og:description metatag;
* `image` - is a new value of og:image metatag.

## Shared Video Page
For vk and facebook bots generated special page with og tags only. This page only for clients whose UserAgent contains "vk.com/dev/Share" or "facebookexternalhit" for vk and facebook bots respectively.

## Tagger Special Video Page
If video page has been requested by browser with IPhone user agent, then video page should launch tagger application with video identifier or redirect user to the App Store.

Affected pages:
* /video/{id}
* /embed/{id}

Tagger launch protocol: 
```
tagger://video/{id}?offset={offset}
```

where:
* `{id}` - mandatory, video identifier on the Portal;
* `{offset}` - optional, offset in seconds from the video start.

Tagger App Store page URL:
```
http://itunes.apple.com/WebObjects/MZStore.woa/wa/viewSoftware?id=293049283&mt=8&uo=6
```

Sample JavaScript code:
```
function startIThrown(){
  document.location = 'tagger://video/asdfjdsdfl';
  setTimeout(function(){
    if(confirm('You do not seem to have iThrown installed, do you want to go download it now?')){
      document.location = 'http://itunes.apple.com/WebObjects/MZStore.woa/wa/viewSoftware?id=293049283&mt=8&uo=6';
    }
  }, 300);
}
```

## Extension Pages
Portal contains next pages for a ClickBerry Browser Extension:

URI | Method | Description 
:-- | :-- | :-- 
/extension | GET | Landing page, initializes extension.
/extension/login | POST | ACS login page, resends wresult via intercom.js library. 
/extension/permissions | GET | Page for Facebook extended permission request. 
/extension/youtube | GET | Landing page for Youtube extension.
/extension/dailymotion | GET | Landing page for Dailymotion extension.
/extension/jwplayer | GET | Landing page for JW Player extension.

Extension ACS Realm should be defined as follows:
```
{PORTAL_URI}/extension/login
```

**NOTE**: return URI same as ACS Realm.

# Administrator Pages
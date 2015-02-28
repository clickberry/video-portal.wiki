# Access Control Service
ACS is a Windows-owned cloud-based service that provides an easy way of authenticating and authorizing users to gain access to web applications and services while allowing the features of authentication and authorization to be factored out of the application code.

It used as Single Sign-On endpoint which aggregates responses from different Identity Providers (IP). They can provide different types of responses and authentication mechanisms which transformed by ACS into single response message.

Also ACS can return responses by using following signalization protocols:
* WS-Federation: response token in the SAML format posted to the relying party web application page. Target: web apps.
* JSNotify: response token in the SWT format notified from the ACS page by leveraging JavaScript callback. Target: mobile apps.

Relying party applications (web, mobile) in ACS identified through realm values:
* Mobile: any URI value; for signalization should be used jsnotify protocol, for instance: uri:application
* Web: callback URL value; for signalization should be used ws-federation protocol, for instance: https://clickberry.tv/account/iplogin

## Identity Providers

To receive list of currently available IP we should send GET request to the next URL: 
```
https://{acsnamespace}.accesscontrol.windows.net/v2/metadata/IdentityProviders.js?protocol={protocol}&realm={realm}&reply_to=&context=&request_id=&version=1.0&callback=ShowSigninPage
```

where:
* acsnamespace: service namespace
* protocol: wsfederation /jsnotify
* realm: url-encoded realm

At that request ACS returns following response:
```
ShowSigninPage( 
[
    { "Name": "Windows Live™ ID", "LoginUrl": "...", "LogoutUrl": "...", "ImageUrl": "...", "EmailAddressSuffixes": [] },
    ...
]);
```

## Cookies
Web applications uses cookie-based authentication. Below presented list of cookies:

Name| Description | HttpOnly | Expiration
:--- | :--- | :--- | :---
cbac | Used for extension user identification. | No | <ul><li>[Persistent](http://en.wikipedia.org/wiki/HTTP_cookie#Persistent_cookie), 2 weeks</li><li>[Session](http://en.wikipedia.org/wiki/HTTP_cookie#Session_cookie)</li></ul>
cbat | Used for users authentication. | Yes | <ul><li>[Persistent](http://en.wikipedia.org/wiki/HTTP_cookie#Persistent_cookie), 2 weeks</li><li>[Session](http://en.wikipedia.org/wiki/HTTP_cookie#Session_cookie)</li></ul>
cbroles | Used by SPAs for proper rendering | No | <ul><li>[Persistent](http://en.wikipedia.org/wiki/HTTP_cookie#Persistent_cookie), 2 weeks</li><li>[Session](http://en.wikipedia.org/wiki/HTTP_cookie#Session_cookie)</li></ul>
cbuid | Used for anonymous user tracking. | Yes | <ul><li>[Persistent](http://en.wikipedia.org/wiki/HTTP_cookie#Persistent_cookie), 2999 years</li></ul>

### Cookies lifecycle

#### cbuid
This cookie should be always presented in the HTTP request. It identifies unique browser which accesses Portal services and not associated with any user.

It is persistent cookie which expiration defined as a 2999 year.

#### cbat / cbac

This cookies identifies authenticated user which accessed Portal. *cbat* used at the server side, *cbac* at the client side (JavaScript).

If user logging in via Portal web interface and checked *Keep me logged in* then cookies will be persistent for a 2 weeks starting with a log in moment.

In the other cases cookies will be session and its expiration controlled by browser.

## Headers

Client applications can be authorized by using bearer tokens. It can be retrieved in response messages while authentication.

This token can be appended in request message like that:

```
Authorization: Bearer imSXTs2OqSrGWzsFQhIXziFCO3rF...
```
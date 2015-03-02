# Overview
Billing subsystem allow client to use JW Player on their sites and receive payments according to tariff.

* [Terms and Definitions](#terms-and-definitions)
* [Subscription Types](#subscription-types)
* [Payments](#payments)

# Terms and Definitions

### JW Player Plugin

Plugin for [JW Player](http://www.jwplayer.com/) which includes [Clickberry Extension SDK](ClickBerry Extension JW Player Plugin).

### Client

Site owner which want to use JW Player with JW Player Plugin.

### User 
A visitor of a client site or the Portal.

### Subscription
Ability to use JW Player Plugin on client site.

### Portal
Clickberry online video portal.

# Use Case
* Client register, create subscription for his site and receive JW Player plugin code.
* Client reconfigure JW Player with our plugin to be able to play interactive videos on his site.
* User create tag by leveraging JW Player with Extension SDK plugin and share interactive video in social network.
* Users in social network by following the shared link can watch an interactive video:
    * on client site;
    * on Portal.

# Subscription Types 
Subscriptions should be one of the following types.

### Free
* Watch video on Portal.
* Video has Clickberry logo as overlay (in case of sharing to social network).
* Behaves same way as Custom and Pro in case of negative balance.

### Basic
* Contains free amount of link redirects to client site (e.g. 10k free, all additional should be payed).
* Price per click:
```
0-10k = $0.0/click
> 10k = $0.001/click
```

### Pro
* Contains free amount of link redirects to client site (e.g. 100k free, all additional should be payed).
* Custom player plugin design.
* Send invoice once per month.
* Price per click: 
```
0-100k = $0.0/click
100k-500k = $0.0005/click
> 1M = $0.0001
```

### Custom
* Contains free amount of link redirects to client site (e.g. 100k free, all additional should be payed).
* Custom player plugin design.
* Ability to use 3-rd party analytic system.
* Ability to use own Facebook/Twitter application in authentication (each registration can be chargeable).
* Send invoice once per month.
* Price per click: 
```
0-100k = $0.0/click
100k-500k = $0.0005/click
> 1M = $0.0001
```

### Notes
Billing system should update client balance each 10 minutes. Thus account balance can became negative.

# Payments
Client can increase account balance via payment transactions processed by payment gateway. For that used [Stripe](Stripe) service.

For each Portal client in Stripe created own account to be able to view payment history and transaction results.

After completion of payment transaction Stripe uses web hooks to notify Portal about transaction result.

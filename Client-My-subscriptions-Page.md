# Overview
Current page shows list of client's subscriptions.

# Design
![My Unicorn](../blob/master/wiki/images/design/client/My_subscriptions.png?raw=true)

# Layout
![My Unicorn](../blob/master/wiki/images/design/client/My_subscriptions_signs.png?raw=true)

## 1. Add subscription
Кнопка "Add subscription".

По клику:
* Открывается страница Add subscription

## 2. Tabs
Табы Basic, Pro, Business, Enterprise.

По клику:
* Открывается список (блоков) подписок

## 3. Drop-down "Status"
Дроп-даун "Status".

Содержит список:
* All statuses
* Available
* Deleted
* Suspended

## 4. Drop-down "Player"
Дроп-даун "Player".

Содержит список:
* Select
* JW player
* Flow player
* Ooyala
* Brightcove

## 5. Statisctics
Кнопка "Statisctics".

По клику:
* Открывается страница Statistics

## 6. How to integrate
Кнопка "How to integate".

По клику:
* Открывается страница Subscription integration

## 7. Delete
Кнопка "Delete".

По клику:
* Открывается поп-ап "Вы уверены?"
* Если "Да", поп-ап закрывается
    * Блок подписки становится полупрозрачным и появляется флажок "Deleted" (см. п. 8)
    * Подписка получает статус "Deleted"

## 8. Deleted
Администратор портала может удалить подписку.

По клику:
* Открывается поп-ап "Вы уверены?"
* Если "Да", поп-ап закрывается
    * Блок подписки становится полупрозрачным и появляется флажок "Deleted" (см. п. 8)
    * Подписка получает статус "Deleted"

## 9. Suspended
Администратор портала может приостановить подписку.

В этом случае:
* Блок подписки становится полупрозрачным и появляется флажок "Suspended"
* Подписка получает статус "Suspended"
# Overview
Current page shows list of client's subscriptions.

# Design
![My Unicorn](../blob/master/wiki/images/design/admin/Clients_subscriptions.png?raw=true)

# Layout
![My Unicorn](../blob/master/wiki/images/design/admin/Clients_subscriptions_signs.png?raw=true)

## 1. Manually enabled on
Чек-бокс  "Manually enabled" в состоянии disabled.

По клику:
* Переключает чек-бокс в состояние enabled
* Активирует подписку вне зависимости от состояния баланса

## 2. Manually enabled off
Чек-бокс  "Manually enabled" в состоянии enabled.

По клику:
* Переключает чек-бокс в состояние disabled
* Снимает правило активации подписки вне зависимости от состояния баланса

## 3. Status / Action
Список.

Содержит пункты:
* Available (подписка активна)
* Deleted (подписка удалена)
    * В данном статусе блок подписки на странице подписок становится полупрозрачным и получает флажок "Deleted"
* Suspended (подписка приостановлена)
    * В данном статусе блок подписки на странице подписок становится полупрозрачным и получает флажок "Suspended"

## 4. Name
Ссылка Name (имя/название клиента).

По клику:
* Открывается страница Statistics



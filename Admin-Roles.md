# Overview
Current page shows list of roles and users in them.

# Design
![My Unicorn](../blob/master/wiki/images/design/admin/Roles.png?raw=true)

# Layout
![My Unicorn](../blob/master/wiki/images/design/admin/Roles_signs.png?raw=true)

## 1, 2. Roles
Табы Roles – список ролей (фиксированный) со счетчиком пользователей внутри роли.

По клику:
* Таб переходит в состояние pressed
* Справа отображается список пользователей, входящих в данную роль (Users in this role)

## 3. Users in this role – поисковая строка
Поисковая строка (живой поиск).

## 4. Users in this role – кнопка Add user
Кнопка Add user.
По клику:
* Добавляет выбранного в поисковой строке пользователя в список Users in this role
* Поисковая строка очищается

## 5. Users in this role – пользователь
Плашка с именем пользователя.

При наведении на плашку отображается иконка "Удалить" (Х).

По клику "Удалить":
* Открывается поп-ап "Вы уверены?"
* Если "Да", поп-ап закрывается
    * Плашка с именем пользователя удаляется из списка
    * Пользователь лишается прав роли
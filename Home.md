## Чтобы заработали Push Notifications с помощью Firebase:

1. Добавить в проект GoogleService-Info.plist, скачанный ранее из Firebase.
2. Необходимо в 
        https://developer.apple.com - личный кабинет(Account) - Certificates, Identifiers & Profiles - Keys
   создать новый ключ. 

   При создании ключа выбрать enable для значения Apple Push Notifications service (APNs). 
   
   После того как ключ был создан, его необходимо сохранить, так как другой возможности его скачать не будет, 
   а без него Push Notifications не будут работать.

3. Затем в Firebase Console - Настройки проекта - Cloud Messaging необходимо загрузить ранее скаченный APNs Key, указав его Key ID и Team ID (можно найти во вкладке View MemberShip - Team ID).

   Настраивать Push Notifications через Firebase можно 2-мя способами: 
    1. с помощью APNs Key;
    2. c помощью сертификатов APNs. 

   Предпочтительней использовать APNs Key.

4. В https://developer.apple.com - личный кабинет(Account) - Certificates, Identifiers & Profiles - Identifiers автоматически добавиться идентификатор приложения.

 
## Как отправить Push Notifications с помощью Firebase Cloud Messaging?

1. Зайти на сайт https://firebase.google.com
2. Нажать на кнопку "Перейти к консоли"
3. Выбрать свой проект
4. Нажать на панель Cloud Messaging
5. Нажать на кнопку "Новое уведомление"
6. Заполнить поля "Название уведомления" и "Текст уведомления".
7. Нажать на кнопку "Отправить тестовое сообщение"
8. Ввести или выбрать токен регистрации FCM
9. Нажать на кнопку "Протестировать"
7. Уведомление отправлено на устройство, с указанным токеном.

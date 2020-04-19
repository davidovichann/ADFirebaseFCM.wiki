## Чтобы заработали Push Notifications с помощью Firebase:

1. Необходимо в 
        https://developer.apple.com - личный кабинет(Account) - Certificates, Identifiers & Profiles - Keys
   создать новый ключ. 

   При создании ключа выбрать enable для значения Apple Push Notifications service (APNs). 
   
   После того как ключ был создан, его необходимо сохранить, так как другой возможности его скачать не будет, 
   а без него Push Notifications не будут работать.

2. Затем в Firebase Console - Настройки проекта - Cloud Messaging необходимо загрузить ранее скаченный APNs Key, указав его Key ID и Team ID (можно найти во вкладке View MemberShip - Team ID).

   Настраивать Push Notifications через Firebase можно 2-мя способами: 
    1. с помощью APNs Key;
    2. c помощью сертификатов APNs. 

   Предпочтительней использовать APNs Key.

3. В https://developer.apple.com - личный кабинет(Account) - Certificates, Identifiers & Profiles - Identifiers автоматически добавиться идентификатор приложения.

 

# Авто backup базы данных Dokku

Бэкапы баз данных необходимы для обеспечения стабильной работы приложений. Есть множество ситуаций, которые могут привести к потере данных:

- Неправильная миграция.
- Полная потеря состояния диска на сервере.
- Случайное удаление базы данных.
- Блокировка аккаунта.

Чтобы быть готовым к подобным проблемам и быстро восстановить работу приложений, нужно настроить автоматический бэкап баз данных на облачное хранилище Amazon AWS S3. Это наиболее популярный и стабильный сервис для хранения файлов. Для небольших баз при ежедневном бэкапе вы потратите не более 1 USD в месяц.

<img src="https://github.com/user-attachments/assets/6daa807d-4c67-4c88-aaf3-d5e9f4f61350" height="400" />

### Создание ключей доступа до S3 bucket

Зарегистрируйтесь на Amazon AWS перейдя по [ссылке](https://aws.amazon.com/).

![image](https://github.com/user-attachments/assets/58c5a61c-3521-4ba2-8e13-863ff248302e)

После регистрации нажмите на имя пользователя в правом верхнем углу и перейдите в раздел “Security credentials”. На странице выберите подраздел “Users”.

![image](https://github.com/user-attachments/assets/6be456fe-b90f-463f-a194-f2f8a4852763)

Затем нажмите кнопку “Add users”.

![image](https://github.com/user-attachments/assets/ba8dcc3f-c13c-4e84-830f-e96e79f93486 "Список пользователей")

Введите имя пользователя и поставьте галочку напротив “Access key - Programmatic access”.

![image](https://github.com/user-attachments/assets/752a2d31-2c3b-4f48-9b03-45da07968843)

Нажмите на “Attach existing policies directly” и поставьте галочку напротив AmazonS3FullAccess.

![image](https://github.com/user-attachments/assets/174c31c3-8f18-4f6f-a4ef-71b7f362d92e)

На странице с вводом тегов никаких действий не требуется.

![image](https://github.com/user-attachments/assets/2d03310c-ed93-44e1-8763-dd7e90b37215)

Нажмите на кнопку “Create user”.

![image](https://github.com/user-attachments/assets/27f7d886-7d6a-4a8b-9a44-7c6d2bed5fb8)

На последнем шаге обязательно скопируйте `Access key ID` и `Secret access key`. Когда вы закроете страницу, то второго шанса скопировать их не будет.

![image](https://github.com/user-attachments/assets/e354fd67-d404-4a69-871d-90e04746bbc6)

### Создание S3 bucket для бэкапов

Откройте страницу сервиса S3, перейдя по [ссылке](https://aws.amazon.com/s3/), и нажмите кнопку “Get Started with Amazon S3”.

![image](https://github.com/user-attachments/assets/7c027812-6144-4704-9fd0-bb6ae9e93778)

Нажмите на кнопку “Create bucket”.

![image](https://github.com/user-attachments/assets/a0c6d268-1861-4d5b-8f1a-94635acd9aae)

Введите имя бакета и нажмите “Create bucket”.

![image](https://github.com/user-attachments/assets/d95fe4a2-03b0-4783-acbc-be7166b6717b)

Если вы увидите такое сообщение, значит bucket был успешно создан.

![image](https://github.com/user-attachments/assets/a68aeb56-5b17-4419-a0ab-860243582077)

### Настройка автобэкапа по времени

Для начала добавьте ключи от AWS к нужной базе данных. Команда указана ниже:

```bash
dokku postgres:backup-auth <service> <aws-access-key-id> <aws-secret-access-key> <aws-default-region>
```

Если заполнить поля данными из AWS, то команда будет выглядеть примерно так:

```bash
dokku postgres:backup-auth app-name-db HNAORHJJ3UUNUQ5TMXIQ boHqYgIweFlOvibZ8u+JHnm2K4PB1hj6jhauP9jk us-east-1
```

Затем необходимо проверить, что бэкап проходит успешно и файл сохраняется в в облаке:

```bash
dokku postgres:backup app-name bucket-name
```

Зайдите в список [buckets](https://s3.console.aws.amazon.com/s3/buckets), перейдите в бакет с бэкапами и посмотрите создался ли бэкап для базы данных.

![image](https://github.com/user-attachments/assets/7a4563d2-066d-42a5-becb-d5bce0bc3e3d)

Теперь добавим настройку, чтобы бэкап создавался ежедневно автоматически.

```bash
dokku postgres:backup-schedule app-name "0 0 * * *" bucket-name
```

📌 Если вы хотите изменить настройки расписания создания бэкапов, то воспользуйтесь сервисом [https://crontab.guru](https://crontab.guru/every-night-at-midnight) и сгенерируйте нужный вам интервал.

### Разворачивание бэкапа в базу на сервере с Dokku

Предположим, что у нас есть бэкап на AWS и мы хотим импортировать его в существующую базу данных на сервере с Dokku.

Скачаем выбранный бэкап на компьютер по кнопке “Download”.

![image](https://github.com/user-attachments/assets/4f442f96-9325-4379-a80b-f7b9c57946d8)

Перейдем в папку загрузки и отправим файл на сервер:

```bash
# переходим в папклу с загрузками
cd ~/Downloads

# отправляем файл на сервер
scp postgres-app-name_db-2022-03-30-22-00-05.tgz root@server-ip:.
```

Подключимся к серверу и импортируем файл с бэкапом в базу данных:

```bash
dokku postgres:import app-name-db < ./postgres-app-name_db-2022-03-30-22-00-05.tgz
```

После импорта можно проверить приложение через панель управления или `rails console`, чтобы удостовериться, что импорт прошел успешно и в базе находятся нужные данные.
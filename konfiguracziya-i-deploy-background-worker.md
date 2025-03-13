# Конфигурация и Deploy background worker

Библиотека Sidekiq и плагины к ней имеют широкий функционал для работы с фоновыми задачами. Типичная фоновая задача создается во время взаимодействия пользователя с интерфейсом приложения. Информация об этой задаче попадает в очередь `Redis`. Если обработчик задач свободен, то он забирает задачу и начинает ее выполнять.

<img src="https://github.com/user-attachments/assets/0544fe1f-fe77-4b2f-b27a-5968603271bb" height="400" />

В этой главе мы рассмотрим три способа создания фоновой задачи:

- Создания отдельного worker файла
- Создание расписания выполнения задач
- Установка Delayed extension

А затем запустим Sidekiq на сервере с Dokku.

### Добавление возможности работы с Redis

Для добавления возможности использования Redis смотрите раздел бонус [здесь](/lessons/ustanovka-dokku-na-virtual-private-server). Если вы уже выполнили предыдущий урок, то можете пропустить настройку - Redis уже настроен. Вы можете увидеть это в файле `docker-compose.yml`.

```yaml
redis:
    image: redis:4.0.12-alpine
    ports:
      - 6379:6379
```

В `docker-compse` файле описано, что необходимо запустить контейнер с официальным образом Redis и прокинуть на localhost порт 6379. Порт 6379 является стандартным для Redis. Rails приложение автоматически подключится к запущенному контейнеру с Redis, используя этот порт.

### Добавление Sidekiq в проект

Добавьте библиотеку в `Gemfile`.

```ruby
gem "sidekiq"
```

Добавьте `Sidekiq` в `config/initializers/sidekiq.rb`.

```jsx
require 'sidekiq'
require 'sidekiq/web'
```

Измените `config/routes.rb` , включив в него панель мониторинга `Sidekiq`.

```ruby
Rails.application.routes.draw do
	# добавьте строчку ниже
	mount Sidekiq::Web => '/sidekiq'
end
```

Создайте worker в `app/sidekiq/hard_job.rb`.

```ruby
class HardJob
  include Sidekiq::Job

  def perform(seconds)
		# имитируем долгую задачу
    sleep seconds
  end
end
```

Теперь запустите в разных терминалах rails и sidekiq.

```bash
# в первом терминале запускаем Rails приложение
rails s

# во втором терминале запускаем Sidekiq
sidekiq
```

Перейдите по адресу [http://localhost:3000/sidekiq/busy](http://localhost:3000/sidekiq/busy) чтобы посмотреть, что `Sidekiq` worker успешно запущен.

![image](https://github.com/user-attachments/assets/232a7dbb-f542-4afe-84aa-94443b24a3e6)

Теперь откройте Rails console в новом терминале командой:

```bash
rails console
```

И запустите фоновую задачу:

```ruby
HardJob.perform_async(30)
```

На странице busy вы должны увидеть, что бэкграунд задача выполняется:

![image](https://github.com/user-attachments/assets/538b2cd0-ff32-46d9-abd4-3fe48207e130)

### Добавление задач по расписанию

Бывают случаи, когда необходимо, чтобы фоновые задачи выполнялись по расписанию. Например, автоматическое формирование и отправка на email пользователей отчета о продажах. Чтобы сделать это, подключим библиотеку `sidekiq-scheduler`. 

Добавьте ее в Gemfile:

```ruby
gem "sidekiq-scheduler"
```

Чтобы иметь возможность видеть список запланированных задач в панели управления `Sidekiq` - пропишите в `config/initializers/sidekiq.rb`:

```ruby
...
require 'sidekiq-scheduler/web'
```

Задачи, которые должны выполняться по расписанию, необходимо добавлять в файл `config/sidekiq.yml`. Создадим его и добавим в него задачу, которую будем запускать каждую минуту:

```ruby
:schedule:
  hard_job:
    cron: '0 * * * * *'   # запускать каждую минуту
    args: [30]
    class: HardJob
```

Перезапустим `Rails` и `Sidekiq`. На странице [Recurring Jobs](http://localhost:3000/sidekiq/recurring-jobs) должна появиться информация о запланированной задаче, которая будет запускаться каждую минуту.

![recurring job page.png](https://cms-strapi.s3.eu-central-1.amazonaws.com/recurring_job_page_5cea9e7d0d.png)

Обратите внимание, что задачу можно выполнить в любой момент по клику на кнопку “Enqueue now”. Это может быть полезно для ручного тестирования приложения.

📌 Легче всего настраивать расписание выполнения задачи с помощью сервиса [https://crontab.guru](https://crontab.guru/).

### Запуск фоновой задачи с помощью Delayed extension

Если предполагается, что в вашем приложении есть много задач, которые необходимо выполнять в фоне, то создавать под каждую задачу собственный worker может быть не очень удобно. Чтобы сэкономить время, вы можете воспользоваться `Delayed extension`, который встроен в Sidekiq.

Для его установки добавьте в `config/initializers/sidekiq.rb`:

```ruby
...
Sidekiq::Extensions.enable_delay!
```

Затем добавьте модель пользователя, чтобы проверить, что `Delayed extension` работает:

```ruby
rails g model user email:string:uniq
```

В модель включите метод `send_email`, который мы будем выполнять с помощью `Sidekiq`:

```ruby
# app/models/user.rb

class User < ApplicationRecord

  def send_email
    sleep 15
  end
end
```

Примените миграции, чтобы таблица пользователей появилась в базе данных:

```bash
rake db:migrate
```

Перезапустите `Rails` и `Sidekiq`, чтобы настройки применились. Затем откройте `rails console` и отправьте задачу на выполнение.

```ruby
# Создаем пользователя
User.create(email: 'test@test.com')

# Находим свежесозданного пользователя
user = User.first

# Отправляем ему email асинхронно
user.delay.send_email
```

В панели управления `Sidekiq` появится информация о задаче.

![image](https://github.com/user-attachments/assets/84e3621f-fc24-4ac5-b603-70fa478f4528)

### Запуск Sidekiq с помощью Dokku

Для запуска Sidekiq на сервере нам потребуется подключить к приложению Redis plugin.

```bash
# Подключаемся к серверу
ssh root@server-ip

# Установка Redis плагина
sudo dokku plugin:install https://github.com/dokku/dokku-redis.git redis

# Создание контейнера с Redis
dokku redis:create app-name-redis

# Подключаем контейнер к приложению
dokku redis:link app-name-redis app-name
```

Добавьте в `Procfile` команду для запуска `Sidekiq`.

```bash
# ...
worker: bundle exec sidekiq
```

Сделайте коммит внесенных изменений и задеплойте приложение:

```bash
git push dokku@server-ip:app-name main
```

Перейдите в раздел Busy в приложении на сервере. Вы заметите, что списки Processes и Jobs пусты. Это значит, что `Sidekiq` не запущен.

![image](https://github.com/user-attachments/assets/29c5048a-17c5-4b52-af35-257b439064ca)

Чтобы `Sidekiq` запустился, нужно запустить контейнер с ним на сервере.

```bash
dokku ps:scale app-name worker=1
```

После того, как контейнер с `Sidekiq` запустится - вы сможете пользоваться всеми его преимуществами для запуска и обработки фоновых задач.

![image](https://github.com/user-attachments/assets/29d8e8f5-ca2e-4617-83f5-5e4f33d8901c)

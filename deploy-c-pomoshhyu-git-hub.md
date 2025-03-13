# Deploy c помощью GitHub

Если вы храните свои проекты на GitHub, то можете воспользоваться GitHub Actions для автоматизации процесса деплоя приложений. Если добавить в проект Dokku GitHub Action, то на каждый commit будет запускаться деплой приложения. В этом уроке мы рассмотрим как это организовать.

<img src="https://github.com/user-attachments/assets/668ac70c-5464-42a5-a4cb-697c4eba9405" height="400" />

### Добавление ключей на GitHub

Откройте репозиторий с вашим приложением на GitHub. Затем перейдите в раздел “Settings” → “Actions” и нажмите кнопку “New repository secret”.

![image](https://github.com/user-attachments/assets/6de8fc6f-05b6-473e-aeae-5c635b8f57ec)

Secrets проекта

В поле “name” введите `PRIVATE_KEY` и в поле “value” ваш приватный ключ, который можно достать командой:

```yaml
pbcopy < ~/.ssh/id_rsa
```

![image](https://github.com/user-attachments/assets/dfd1cb04-b62d-4bc7-9d3c-75fdadd242cf)

Добавление private ssh key

Нажмите на “Add secret”, чтобы настройки успешно применились.

Затем добавьте еще два секрета:

- `HOST` - хост или IP адрес сервера. Например, your-domain.com или 192.168.0.1.
- `PROJECT` - имя вашего Dokku приложения. Например, app-name.

 
### Добавление GitHub Action

Чтобы добавить GitHub Action, нужно создать файл `main.yml` со следующим содержимым:

```yaml
# Путь до файла
# .github/workflows/main.yml

# Содержимое файла main.yml

name: CD

on:
  push:
    branches:
      - main
      - master

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v1
      - name: Dokku deploy
        uses: vitalyliber/dokku-github-action@v7.0
        env:
          PRIVATE_KEY: ${{ secrets.PRIVATE_KEY }}
          HOST: ${{ secrets.HOST }}
          PROJECT: ${{ secrets.PROJECT }}
          APP_CONFIG: ${{ secrets.APP_CONFIG }}
```

Сделайте commit и отправьте изменения на GitHub.

### Проверка работоспособности

Перейдите на вкладку “Actions” в проекте и проверьте, что ваше приложение успешно залилось. 

![image](https://github.com/user-attachments/assets/877e414b-2632-4ecd-89dd-8079f1bfc387)

📌 Если вы видите зеленую галочку - это значит, что деплой завершился успешно. Если же напротив коммита появился красный крестик, то есть какая-то проблема - нажмите на него, чтобы увидеть детали.
# Тг бот включающий в себя:

- Режим ответов на вопросы;
- Генерация изображений;
- Пересылка из ВКонтакте в Telegram;
- Временная почта: Мгновенное создание одноразового почтового ящика.

# Быстрый старт
### Докер образ можно будет скачать по ссылке:

```
https://hub.docker.com/repository/docker/whgds1360/my-big-project-tg-bot/general
```
### До запуска создайте файл "config.env":
```
config.env

# Получем у BotFather
TG_TOKEN=8736...

# Строка для подключения к вашей бд
DB_URL=mysql+pymysql://root@host...

# Берем с официального сайта Groq
AI_API_KEY=gsk_RQbJy...

# Название модели тоже с сайта Groq
AI_MODEL=...
```

### Далее создаем контейнер с образом и передаем в него наш конфиг

```
docker run --env-file <Путь до конфига> whgds1360/my-big-project-tg-bot:latest
```

### Установка зависимостей
```
pip install -r requirements.txt
```

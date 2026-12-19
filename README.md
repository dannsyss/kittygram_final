# Kittygram — контейнеризация и деплой

Финальное задание инфраструктурного спринта Яндекс Практикума: взять сервис
Kittygram (Django-бэкенд, React-фронтенд) и запустить его в контейнерах с CI/CD.

## Что внутри

```
backend/            Django REST API для котов и их достижений
frontend/           одностраничное приложение на React
nginx/              конфигурация обратного прокси и Dockerfile
docker-compose.yml  бэкенд, фронтенд, шлюз и база данных
tests/              проверки Практикума для compose-сборки
```

## Что требовалось по заданию

- Запустить Kittygram в контейнерах.
- Собирать и публиковать образы на Docker Hub.
- Деплоить на сервер через GitHub Actions по каждому пущу в `main`.
- Отправлять сообщение в Telegram после успешного деплоя.

## Требования

- Docker с плагином Compose
- Файл `.env` с секретами (шаблон — `.env.example`)

## Как запустить

```bash
cp .env.example .env      # заполнить секреты
docker compose up -d --build
```

Шлюз после этого отдаёт приложение на 80 порту.

## Тесты

```bash
pip install -r backend/requirements.txt
pytest
```

Проверки валидируют, что compose-файл ссылается на нужные образы, что все
необходимые файлы на месте и что настройки заполнены.

## Примечания

Workflow `.github/workflows/main.yml` требует секретов `DOCKER_USERNAME`,
`DOCKER_PASSWORD`, `TELEGRAM_TOKEN` и `TELEGRAM_TO`. Без них шаг логина в
Docker Hub падает — остальные джобы после него не выполняются.

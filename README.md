# DRF CI/CD Homework

## Что настроено
- Django + DRF приложение запускается в Docker через `gunicorn` + `nginx`.
- PostgreSQL запускается отдельным контейнером, данные хранятся в volume.
- GitHub Actions workflow: `tests -> lint -> build -> deploy`.
- Docker image собирается и публикуется в Docker Hub.
- Деплой на сервер выполняется по SSH после успешных тестов/линта/сборки.

## Локальный/серверный запуск
1. Скопировать шаблон переменных окружения:
   ```bash
   cp .env.template .env
   ```
2. Заполнить `.env` реальными значениями.
3. Запустить:
   ```bash
   docker compose up -d --build
   ```
4. Проверка:
   - `http://<SERVER_IP>/admin/`
   - `http://<SERVER_IP>/swagger/`

## CI/CD (GitHub Actions)
Workflow: `.github/workflows/ci.yml`

Триггеры:
- `push` в ветки `main`, `default`, `ci-cd-homework`
- `pull_request` в `main`, `default`

Этапы:
1. **Tests** — установка зависимостей, миграции, `python manage.py test` (PostgreSQL service).
2. **Lint** — `flake8 .`
3. **Build** — сборка Docker image и push в Docker Hub (`latest` и `${{ github.sha }}`).
4. **Deploy** — SSH-подключение к серверу, `docker compose pull web`, `docker compose up -d --remove-orphans`.

## GitHub Secrets
Добавить в `Settings -> Secrets and variables -> Actions`:

- `DOCKER_HUB_USERNAME` — логин Docker Hub
- `DOCKER_HUB_ACCESS_TOKEN` — access token Docker Hub (Read/Write)
- `SERVER_HOST` — IP/домен сервера
- `SERVER_USER` — SSH пользователь
- `SERVER_SSH_KEY` — приватный SSH-ключ (полное содержимое, включая BEGIN/END)

## Сервер (требования)
- Установлены Docker и Docker Compose plugin.
- Проект размещён в `/var/www/drf`.
- В `/var/www/drf/.env` заданы рабочие переменные (не коммитится).
- Открыты порты `22`, `80`, `443` (UFW). Порт приложения `8000` наружу не публикуется, доступ идёт через Nginx на `80`.
- SSH доступ по ключу.

## Важно по безопасности
- `.env` не хранится в git (используется `.env.template`).
- Секреты передаются только через GitHub Secrets.
- Если токен/ключ был опубликован, его нужно перевыпустить/заменить.

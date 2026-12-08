# DRF CI/CD Homework

Учебный Django + DRF проект с автоматизированным CI/CD на GitHub Actions.

## Что реализовано
- **Django + DRF** приложение (курсы/уроки/пользователи, JWT, Swagger).
- **Gunicorn + Nginx**: приложение запускается через `gunicorn`, статика/запросы проксируются через `nginx`.
- **Docker / Docker Compose**: сервисы `web` (Django+Gunicorn), `nginx`, `db` (PostgreSQL) с volume для БД.
- **CI/CD (GitHub Actions)**: пайплайн `tests -> lint -> build -> deploy`.
- **Docker Hub**: сборка и публикация образа.
- **Деплой на сервер по SSH**: автоматическое обновление контейнеров после успешных проверок.

## Структура деплоя
- `Dockerfile` — сборка образа приложения (gunicorn).
- `docker-compose.yml` — запуск `web` + `nginx` + `db`.
- `nginx/nginx.conf` — reverse proxy на `web:8000`, раздача `/static/` и `/media/`.
- `.env.template` — шаблон переменных окружения (без секретов).

## Быстрый запуск (сервер/локально)
1. Склонировать репозиторий и перейти в папку проекта:
   ```bash
   git clone https://github.com/Irina-Koh/drf.git
   cd drf
   ```
2. Создать `.env` из шаблона и заполнить значения:
   ```bash
   cp .env.template .env
   ```
3. Запустить контейнеры:
   ```bash
   docker compose up -d --build
   ```
4. Проверить:
   - `http://<SERVER_IP>/admin/`
   - `http://<SERVER_IP>/swagger/`

## CI/CD Workflow
Файл: `.github/workflows/ci.yml`

### Триггеры
- `push` в ветки: `main`, `default`, `ci-cd-homework`
- `pull_request` в ветки: `main`, `default`

### Этапы
1. **Tests** (блокирующий)
   - поднимается PostgreSQL service
   - устанавливаются зависимости
   - выполняются миграции
   - запускаются тесты: `python manage.py test`
2. **Lint** (после tests)
   - проверка кода: `flake8 .`
3. **Build** (после lint, только для `push`)
   - login в Docker Hub
   - build + push образа: `DOCKER_HUB_USERNAME/drf:latest` и `DOCKER_HUB_USERNAME/drf:${{ github.sha }}`
4. **Deploy** (после build, только для `push`)
   - SSH на сервер
   - `docker compose pull web`
   - `docker compose up -d --remove-orphans`

> Если тесты/линт падают, сборка и деплой не выполняются.

## GitHub Secrets (обязательно)
Добавить в репозитории: **Settings → Secrets and variables → Actions → New repository secret**

- `DOCKER_HUB_USERNAME` — логин Docker Hub (например `arina200991`)
- `DOCKER_HUB_ACCESS_TOKEN` — Docker Hub access token (Read/Write)
- `SERVER_HOST` — IP/домен сервера (например `81.26.183.182`)
- `SERVER_USER` — пользователь SSH (например `irina`)
- `SERVER_SSH_KEY` — приватный SSH-ключ (полностью, включая `BEGIN/END`)

## Настройка сервера (кратко)
- Установлены Docker и Docker Compose plugin.
- Проект расположен в `/var/www/drf`.
- На сервере есть `/var/www/drf/.env` (не в git).
- Открыты порты UFW: `22`, `80`, `443` (порт `8000` наружу не открыт, доступ через Nginx на `80`).
- SSH доступ по ключу.

## Переменные окружения
См. шаблон: `.env.template`  
Реальный `.env` в git не хранится.

## Проверка после деплоя
- `http://<SERVER_IP>/admin/` → редирект на логин (302)
- `http://<SERVER_IP>/swagger/` → Swagger UI (200)

## Примечание по безопасности
Если секреты/токены случайно публиковались, их нужно перевыпустить и обновить в GitHub Secrets / `.env` на сервере.

# Learning Resource API

Учебный backend-проект на Django/DRF для управления курсами и уроками, подписками на обновления курсов и оплатами (Stripe / наличные). В проекте есть JWT-авторизация, документация OpenAPI/Swagger, Celery-задачи для уведомлений и деактивации неактивных пользователей.

## Стек

- Python 3.12+ (рекомендуется)
- Django 6 + Django REST Framework
- PostgreSQL
- Redis
- Celery + django-celery-beat
- JWT (`djangorestframework-simplejwt`)
- Stripe (оплата картой)
- drf-spectacular / drf-yasg (документация)

## Структура проекта

- `lerning_app/` — настройки Django, корневые URL, Celery-конфигурация.
- `materials/` — курсы, уроки, подписки на курс, уведомления об обновлениях.
- `users/` — пользователь (`email` как логин), платежи, регистрация/профиль/JWT.
- `manage.py` — точка входа Django.
- `requirements.txt` — Python-зависимости.
- `docker-compose.yml` — запуск через Docker.

## Переменные окружения

Создайте файл `.env` в корне проекта (рядом с `manage.py`). Пример:

```env
# Django
SECRET_KEY=django-insecure-change-me

# PostgreSQL (значения должны совпадать с сервисом db в docker-compose)
DATABASE_NAME=learning_resource
DATABASE_USER=postgres
DATABASE_PASSWORD=postgres
DATABASE_HOST=db
DATABASE_PORT=5432

# Stripe (тестовый ключ)
SECRET_KEY_1=sk_test_...

# Celery / Redis
CELERY_BROKER_URL=redis://redis:6379/0
CELERY_RESULT_BACKEND=django-db

# Email (по умолчанию письма выводятся в консоль)
EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend
DEFAULT_FROM_EMAIL=noreply@example.com
```

> Для локального запуска без Docker замените `DATABASE_HOST=db` на `DATABASE_HOST=localhost` и укажите доступные локальные PostgreSQL/Redis.

## Запуск через Docker (рекомендуется)

### 1. Подготовка

- Установите Docker Desktop (с Docker Compose).
- Создайте `.env` (см. пример выше).

### 2. Сборка и запуск

```bash
docker compose up --build
```

Будут подняты сервисы:
- `web` — Django-приложение (`http://localhost:8000`)
- `db` — PostgreSQL
- `redis` — Redis
- `celery` — Celery worker
- `celery-beat` — Celery Beat (периодические задачи)

### 3. Миграции и создание суперпользователя

В отдельном терминале:

```bash
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
```

### 4. (Опционально) Загрузка фикстур

```bash
docker compose exec web python manage.py loaddata users/fixtures/groups.json
docker compose exec web python manage.py loaddata users/fixtures/users.json
docker compose exec web python manage.py loaddata materials/fixtures/courses.json
docker compose exec web python manage.py loaddata materials/fixtures/lessons.json
docker compose exec web python manage.py loaddata users/fixtures/payments.json
```

> Фикстуры загружайте только при необходимости и с учетом зависимостей между данными.

## Локальный запуск (без Docker)

1. Создайте и активируйте виртуальное окружение:

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# Linux/macOS
# source .venv/bin/activate
```

2. Установите зависимости:

```bash
pip install -r requirements.txt
```

3. Поднимите PostgreSQL и Redis локально, создайте `.env` с локальными хостами.

4. Примените миграции и запустите сервер:

```bash
python manage.py migrate
python manage.py runserver
```

5. Запустите Celery (в отдельных терминалах):

```bash
celery -A lerning_app worker -l info
celery -A lerning_app beat -l info
```

> На Windows для Celery worker может потребоваться пул `solo`: `celery -A lerning_app worker -l info -P solo`.

## Основные URL

- Админка: `http://localhost:8000/admin/`
- Swagger (drf-spectacular): `http://localhost:8000/api/schema/swagger-ui/`
- OpenAPI schema: `http://localhost:8000/api/schema/`
- ReDoc: `http://localhost:8000/api/schema/redoc/`

### Пользователи (`/users/`)

- `POST /users/register/` — регистрация
- `POST /users/login/` — получение JWT (`access`/`refresh`)
- `POST /users/token/refresh/` — обновление access-токена
- `GET/PATCH /users/profile/` — профиль текущего пользователя
- `GET /users/users/` — список пользователей (только staff)
- `POST /users/pay/` — создание платежа (Stripe session или наличные)
- `GET /users/payment/status/<session_id>/` — проверка статуса платежа
- `GET /users/payment/success/` / `GET /users/payment/cancel/` — callback-страницы

### Курсы и уроки (`/materials/`)

- `GET/POST /materials/courses/` — список/создание курсов
- `GET/PUT/PATCH/DELETE /materials/courses/<id>/` — операции с курсом
- `GET /materials/lessons/` — список уроков
- `POST /materials/lessons/create/` — создание урока
- `GET /materials/lessons/<id>/` — детали урока
- `PUT/PATCH /materials/lessons/<id>/update/` — обновление урока
- `DELETE /materials/lessons/<id>/delete/` — удаление урока
- `POST /materials/subscribe/` — подписка/отписка на курс (`course_id`)

## Аутентификация

API по умолчанию требует JWT-аутентификацию (`IsAuthenticated`), кроме регистрации/логина/refresh.

Пример получения токена:

```bash
curl -X POST http://localhost:8000/users/login/ \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "your_password"}'
```

Использование токена:

```bash
curl http://localhost:8000/materials/courses/ \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

## Фоновые задачи (Celery)

- `materials.tasks.send_course_update_notification` — рассылка писем подписчикам при обновлении курса (с cooldown 4 часа).
- `users.tasks.deactivate_inactive_users` — деактивация пользователей, не заходивших более 30 дней (расписание настраивается через Celery Beat).

Для работы задач должны быть запущены `redis`, `celery worker` и `celery beat`.

## Полезные команды

```bash
# Проверка миграций
python manage.py makemigrations --check --dry-run

# Тесты
python manage.py test

# Создание суперпользователя
python manage.py createsuperuser

# Линт (если используется в окружении)
ruff check .
```

В Docker те же команды выполняются через `docker compose exec web ...`.

## Примечания

- `.env` содержит секреты — не коммитьте его в репозиторий.
- Для Stripe используйте тестовый ключ (`sk_test_...`).
- В режиме разработки email по умолчанию отправляется в консоль (`console.EmailBackend`).
- Корень Django-проекта в настройках: модуль `lerning_app.settings`.

# Kittygram

Учебное приложение для публикации карточек котиков. Пользователи могут создать
аккаунт, загрузить фотографию и редактировать свои карточки. API использует
Django REST Framework, клиент написан на React. Gunicorn обслуживает Django,
Nginx раздаёт фронтенд, статику и медиа, PostgreSQL хранит данные.

## Локальная конфигурация

Скопируйте `.env.example` в `.env` и заполните `POSTGRES_PASSWORD` и
`SECRET_KEY` случайными значениями. `POSTGRES_DB` и `POSTGRES_USER` задают имя
базы и пользователя. `DB_HOST=db` и `DB_PORT=5432` указывают на сервис Compose.
В `ALLOWED_HOSTS` перечислите разрешённые хосты через запятую. Для локального
запуска оставьте `localhost,127.0.0.1`. `DEBUG` управляет режимом отладки,
`TIME_ZONE` задаёт часовой пояс. Файл `.env` используется локально.

## Запуск из исходников

```bash
docker compose up --build -d
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py collectstatic --noinput
```

Откройте [Kittygram](http://localhost:8001/). Gateway слушает только loopback.
Для входа в админку можно создать пользователя командой
`docker compose exec backend python manage.py createsuperuser`.

## Сборка и запуск опубликованных образов

В настройках репозитория GitHub добавьте два секрета Actions.
`DOCKERHUB_USERNAME` — логин Docker Hub, `DOCKERHUB_TOKEN` — токен с правом записи.
Укажите этот же логин в трёх ссылках на образы в `docker-compose.production.yml`.
При каждом пуше GitHub Actions запускает Ruff, тесты Django, фронтенда и
проверки конфигурации. После успешных проверок в `main` или `master`
публикуются три образа для Linux AMD64 и ARM64.

```bash
docker compose stop
docker compose -f docker-compose.production.yml pull
docker compose -f docker-compose.production.yml up -d
docker compose -f docker-compose.production.yml exec backend python manage.py migrate
docker compose -f docker-compose.production.yml exec backend python manage.py collectstatic --noinput
```

Этот же порядок подходит для ручного обновления. Именованные тома сохраняют
базу PostgreSQL, фотографии и общую статику. Контейнер `frontend` копирует
сборку в том и завершается с кодом 0. Чтобы проверить сохранность данных,
перезапустите контейнеры командой `docker compose -f docker-compose.production.yml restart`.

## Проверки

Из корня репозитория установите `tests/requirements.txt`. Скопируйте
`tests.yml.example` в `tests.yml` и укажите логины GitHub и Docker Hub.
Taski для локальных тестов должен работать на `http://localhost:8000/`.

```bash
ruff check backend
(cd backend && python manage.py test)
(cd frontend && npm ci && CI=true npm test -- --watchAll=false)
python -m pytest -m "not local and not dockerhub"
python -m pytest -m local
python -m pytest -m dockerhub
```

Локально прошли Ruff, тесты Django и React и 18 проверок конфигурации и
работающих приложений. Через gateway проверены регистрация, вход, создание и
редактирование карточки, загрузка фотографии, статика админки и сохранность
карточки и файла после перезапуска. Группа `dockerhub` проверяет опубликованные образы.

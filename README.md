# SVK Web App

Веб-приложение на базе **Node.js / Express** с поддержкой сессий в SQLite, подключением к MS SQL, анимациями **GSAP** и конфигурацией деплоя на **Amvera** (`amvera.yml`).

## Стек технологий

- **Backend:** Node.js 20, Express 5, `express-session`, `connect-sqlite3`, `mssql`, `dotenv`
- **Frontend:** HTML, CSS, JavaScript, GSAP

## Переменные окружения

Создайте файл `.env` в корне проекта и укажите необходимые параметры подключения к БД и секрет сессии.

## Запуск локально

```bash
npm install
npm run dev
```

## Деплой

Проект содержит конфигурацию `amvera.yml` для развёртывания на платформе Amvera (порт `3000`, persistent storage `/data`).

## Лицензия

MIT

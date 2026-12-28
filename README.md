# NEXUS OS Web

Личное рабочее пространство в браузере: свободный холст виджетов, страницы, темы, сохранение и экспорт конфига.

Сайт: https://fulloran.github.io/nexus-os-web/ · [Политика конфиденциальности](https://fulloran.github.io/nexus-os-web/privacy.html)

Все данные (положение виджетов, тема, заметки, задачи, настройки) хранятся в `localStorage` браузера. Конфиг можно сохранить, скачать и импортировать в меню шестерёнки → «Конфиг вида».

## Gemini AI на GitHub Pages

Открой **Настройки** (шестерёнка) → **Gemini AI** → вставь свой ключ Gemini API и нажми «Сохранить ключ». Ключ хранится только в этом браузере (`localStorage`), в репозиторий не попадает. Простые команды работают и без ключа.

## Google Classroom (публичный сайт, для всех)

Синхронизация работает без сервера: приложение обращается к `classroom.googleapis.com` напрямую из браузера с токеном пользователя. Задания каждого пользователя хранятся только в его `localStorage`. Сайт использует общий OAuth Client ID, поэтому в окне «Синхронизация Google Classroom» поле можно оставить пустым; при необходимости каждый может ввести свой Client ID.

### Как владельцу открыть вход для всех аккаунтов

Пока OAuth-приложение в режиме **Testing**, Google разрешает вход только добавленным тестовым пользователям. Чтобы входить могли все:

1. [OAuth consent screen](https://console.cloud.google.com/apis/credentials/consent) → User Type **External** → Publishing status **In Production** → **Publish**.
2. Заполнить App name `NEXUS OS Web`, support email, **Authorized domains** (`fulloran.github.io`, подтверждается через Search Console), **Homepage** `https://fulloran.github.io/nexus-os-web/`, **Privacy policy** `https://fulloran.github.io/nexus-os-web/privacy.html`.
3. Добавить scopes только на чтение: `https://www.googleapis.com/auth/classroom.courses.readonly` и `https://www.googleapis.com/auth/classroom.coursework.me.readonly`.
4. [Credentials](https://console.cloud.google.com/apis/credentials) → OAuth 2.0 Client ID веб-приложения → **Authorized JavaScript origins**: `https://fulloran.github.io`, `http://127.0.0.1:4173`, `http://localhost:4173`.
5. Нажать **Verify App** и отправить заявку на проверку чувствительных scope Classroom (демо-видео, пояснение, политика конфиденциальности). После одобрения ограничение на тестовых пользователей снимается.

До завершения верификации каждый пользователь может вставить собственный Client ID в окне синхронизации (инструкция есть прямо в приложении).

Вкладка «Умный импорт текста» разбирает скопированный из Classroom список через Gemini по ключу из настроек (или через локальный сервер, если он запущен).

## Локальный сервер (опционально)

Для серверного Gemini запусти `npm.cmd start` в проекте — страница на GitHub Pages автоматически подключится к `http://127.0.0.1:4173`. Адрес API можно переопределить через `localStorage.setItem('nexus_api_base_v1', 'https://...')`.

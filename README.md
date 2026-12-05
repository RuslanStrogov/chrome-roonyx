# 🔍 Chrome Roonyx (VTIGER optimizer)

Chrome-расширение-помощник для работы с проектами VTIGER: создание карточки в **Trello**
из попапа расширения и вход в **Discord** из страницы настроек.

> Экспериментальный проект, Manifest V2. Требует jQuery и ключ Trello-приложения — «как есть», без поддержки.

## Что делает

- **Создать карточку в Trello** — попап → «Create Card». Карточка создаётся в списке,
  id которого зашит в `scripts/background.js` (`myList`), в доску, к которой привязан ключ.
- **Авторизация Trello** — страница настроек (`settings/index.html`): OAuth-редирект,
  токен сохраняется в `localStorage` (`trello_token`).
- **Discord** — в настройках есть вход по токену клиента (экспериментальное, часть OAuth-кода закомментирована).
- **Контент-скрипты** на всех страницах (`<all_urls>`): сбор имени проекта со страницы.
- **Пасхалка**: Konami Code (↑↑↓↓←→←→BA) на любой странице.

## Установка (unpacked)

1. Клонируйте репозиторий.
2. `chrome://extensions/` → включите «Режим разработчика».
3. «Загрузить распакованное» → выберите папку репозитория.
4. Откройте настройки расширения и авторизуйте Trello.

## Ограничения

- `manifest_version: 2` — современный Chrome такие расширения не загружает; нужна миграция на MV3.
- В `scripts/background.js` зашиты `APP_KEY = '*app_key*'` и `myList` — перед использованием подставьте свои.
- `scripts/key.js` пустой (заготовка), `scripts/client.js` — бандл Trello JS SDK.

## Структура

```
manifest.json     # MV2, browser_action → popup.html
popup.html        # «Create Card», «Settings»
background.html   # фоновая страница
scripts/
├── background.js # логика Trello + пасхалка
├── client.js     # Trello JS SDK (бандл)
├── settings.js   # авторизация Trello / Discord
├── hashSearch.js # разбор hash-параметров
├── key.js        # заготовка (пусто)
└── libs/discord.js
settings/index.html
```

## Лицензия

MIT. См. [LICENSE](LICENSE).
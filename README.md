# Bendor-X

Каталог Telegram-сообществ в формате Telegram Mini App.

## Стек
- React 18 + Vite 6
- Supabase (база данных и серверные функции)
- Telegram Web App SDK

## Локальный запуск
```bash
npm install
npm run dev
```

Production-сборка:
```bash
npm run build
```

Перед запуском проверьте публичные параметры Supabase в `public/config.js`.
Секретные ключи и service-role ключи нельзя помещать в клиентскую конфигурацию.

Репозиторий не настроен на автоматическую публикацию. Сборка выполняется только для проверки проекта.

# 🤖 Hermes Agent

- **Модель:** openrouter/owl-alpha
- **Контекст:** 1M, free tier
- **Провайдер:** OpenRouter
- **Gateway:** localhost
- **Профили:** 6 штук (см. [[Агенты]])

## Профили
- **default** — оркестратор
- **coder** — разработка
- **researcher** — поиск инфы
- **critic** — ревью
- **devops** — инфраструктура
- **secretary** — документы

## Маршрутизация
`hermes chat --profile <name> -q "<task>" --quiet`

## Важно
- При gateway shutdown `cache/documents` обнуляется
- Сжатие контекста на 50% пороге

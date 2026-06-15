# Hermes Agent

- **Model:** openrouter/owl-alpha
- **Kontekst:** 1M, free tier
- **Provayder:** OpenRouter
- **Gateway:** localhost
- **Profili:** 6 shtuk (sm. [[Agenty]])

## Profili
- **default** — orkestrator
- **coder** — razrabotka
- **researcher** — poisk infi
- **critic** — revyu
- **devops** — infrastruktura
- **secretary** — dokumenty

## Marshrutizaciya
```
hermes chat --profile <name> -q "<task>" --quiet
```

## Vazhno
- Pri gateway shutdown cache/documents obnulyaetsya
- Szhatie konteksta na 50% poroge

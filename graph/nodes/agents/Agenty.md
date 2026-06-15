# Agenty (Multi-Agent Network)

## Profili

| Profil | Rol | Model | Prefiks |
|--------|-----|-------|---------|
| default | Orkestrator | openrouter/owl-alpha | — |
| coder | Razrabotka | openrouter/owl-alpha | [Coder] |
| researcher | Issledovaniya | openrouter/owl-alpha | [Researcher] |
| critic | Revyu | openrouter/owl-alpha | [Critic] |
| devops | Infrastruktura | openrouter/owl-alpha | [DevOps] |
| secretary | Dokumenty | openrouter/owl-alpha | [Secretary] |

## Routing (gibrid)
1. Nuzhna infa? -> researcher -> TZ -> coder -> critic
2. Ne nuzhna? -> coder -> critic
3. Infra? -> devops
4. Dokumenty? -> secretary

## Zapusk
```
hermes chat --profile <name> -q "<task>" --quiet
```

## Pravila
- Orkestrator ne delaet rabotu sam
- TZ ot researcher — kompaktno, bez vody
- Critic vsegda posledniy pered finalom
- Cikl ispravleniy >2 -> orkestrator analiziruyet bloker

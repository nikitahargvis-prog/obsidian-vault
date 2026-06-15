# Protokol pamyati OWL

> Etot fayl — instrukciya dlyaagenta. Pri kazhdom vazhnom sobytii obnovlyat graf pamyati v Obsidian.

## Kogda obnovlyat graf

1. **Novaya informaciya o polzovatele** — obnovit `graph/nodes/people/Nikita_Vikont.md`
2. **Novyy proekt ili izmenenie statusa** — obnovit uzol proekta
3. **Novyy agent / profil** — obnovit `graph/nodes/agents/Agenty.md`
4. **Vazhnyy fakt / konvenciya** — sozdat novyy uzol v `graph/nodes/tech/` ili `graph/nodes/tasks/`
5. **Zavershenie etapa** — obnovit status proekta + dobavit zapis v `daily/`
6. **Izmenenie nastroek** — obnovit sootvetstvuyushchiy uzol

## Kak obnovlyat

1. Prochitat tekuchchiy uzol: read_file("/root/ObsidianVault/graph/nodes/...")
2. Obnovit soderzhanie cherez patch ili write_file
3. Obnovit Mermaid-diagrammu v `graph/views/Graf_pamyati.md` esli izmenilis svyazi
4. Zakomitit: cd /root/ObsidianVault && git add -A && git commit -m "..." && git push

## Ekonomiya tokenov

- Vmesto zagruzki vsego konteksta pri starte — chitat tolko nuzhnyy uzel
- Detali hryatsya v uzlah, ne v system prompt
- Pri starte sessii: prochitat `graph/views/Graf_pamyati.md` dlya obshchoy kartiny
- Pri vypolnenii zadachi: prochitat tolko relevantnyy uzel
- Ne duplicirovat informaciyu — ispolzovat [[wikilinks]]

## Struktura hraneniya

```
graph/
├── nodes/
│   ├── people/      # Lyudi
│   ├── projects/    # Proekty
│   ├── tech/        # Tehnologii
│   ├── tasks/       # Zadachi
│   └── agents/      # Agenty
├── edges/           # Svyazi (esli nuzhny otdelno)
└── views/           # Predstavleniya (Mermaid)
    └── Graf_pamyati.md   #glavnyy vid
```

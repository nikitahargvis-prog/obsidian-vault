# Graf pamyati — OWL

> Avtomaticheski obnovlyaetsya. Uzly — otdelnyye zametki v `graph/nodes/`. Svyazi cherez `[[wikilinks]]`.

## Obshchiy graf

```mermaid
graph LR
    subgraph Lyudi
        NVK["Nikita Vikont"]
        SOL["Solomonova A.M."]
        SAV["Saveleva E.V."]
    end
    subgraph Proekty
        DIP["Diplomnaya rabota"]
        BOT["Frelans-boty"]
    end
    subgraph Tehnologii
        HA["Hermes Agent"]
        OV["Obsidian Vault"]
        PKTK["CHPOU PKTK"]
    end
    subgraph Agenty
        AG["Agenty"]
        CR["Coder"]
        RS["Researcher"]
        CT["Critic"]
        DV["DevOps"]
        SC["Secretary"]
    end
    NVK -->|"pishet"| DIP
    NVK -->|"stroyit"| BOT
    SOL -->|"rukovodit"| DIP
    SAV -->|"predsedatel MTsK"| PKTK
    NVK -->|"polzuetsya"| HA
    NVK -->|"polzuetsya"| OV
    NVK -->|"uchitsya v"| PKTK
    DIP -->|"trebovaniya"| PKTK
    BOT -->|"rabotaet cherez"| HA
    HA -->|"sostoit iz"| AG
    AG --> CR
    AG --> RS
    AG --> CT
    AG --> DV
    AG --> SC
```

## Graf -> Diplom

```mermaid
graph TD
    NVK["Nikita Vikont"]
    DIP["Diplomnaya rabota"]
    TOPIC["Oblachnaya platforma"]
    SOL["Solomonova A.M."]
    REQ["TreBovaniya GOST"]
    FILES["Fayly"]
    NVK --> DIP
    DIP -->|"tema"| TOPIC
    DIP -->|"rukovoditel"| SOL
    DIP -->|"trebovaniya"| REQ
    DIP --> FILES
    FILES --> D1["diplom_vikont_corrected.docx"]
    FILES --> D2["TreBovaniya_k_diplomnym_rabotam.pdf"]
```

## Graf -> Mulagentnaya set

```mermaid
graph LR
    ORC["Orkestrator (default)"]
    RS["Researcher"]
    CR["Coder"]
    CT["Critic"]
    DV["DevOps"]
    SC["Secretary"]
    ORC -->|"nuzhna infa?"| RS
    ORC -->|"nuzhen kod?"| CR
    ORC -->|"nuzhna infra?"| DV
    ORC -->|"nuzhny dokumenty?"| SC
    RS -->|"TZ"| CR
    CR -->|"kod"| CT
    CT -->|"OK"| ORC
    CT -->|"NET — zamechaniya"| CR
```

## Navigaciya

- [[Nikita Vikont]]
- [[Diplomnaya rabota]]
- [[Agenty]]
- [[Hermes Agent]]
- [[Obsidian Vault]]
- [[CHPOU PKTK]]

_Obnovleno: 2026-06-15_

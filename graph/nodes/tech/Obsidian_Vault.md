# Obsidian Vault

- **Put:** /root/ObsidianVault
- **Git repo:** nikitahargvis-prog/obsidian-vault
- **SSH key:** /root/.ssh/id_ed25519_obsidian
- **Sinhronizaciya:** Git+SSH (predpochtitelno), WebDAV kak fallback
- **iOS:** Working Copy Pro + Obsidian

## Struktura
- notes/ — zametki
- daily/ — ezhednevnye logi
- projects/ — proekty
- tasks/ — zadachi
- graph/ — graf pamyati (nodes, edges, views)

## Git komandy
```
cd /root/ObsidianVault && git add -A && git commit -m "..." && git push
```

## Vazhno
- Fine-grained PATs ne rabotayut (403) — ispolzovat Classic token ili SSH

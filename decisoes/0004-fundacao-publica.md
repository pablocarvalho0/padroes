# 0004. Fundação compartilhada pública na conta pessoal

- Status: aceita
- Data: 2026-12-10

## Decisão

`padroes`, `site-template` e `workflows` ficam públicos em `pablocarvalho0`.

## Por quê

Workflows reutilizáveis e repos-modelo só funcionam entre orgs diferentes sem atrito quando o
repo é público (privado entre orgs exige GitHub Enterprise). Padrão de código não é segredo; o que
é sensível fica nos repos `*-interno` de cada org.

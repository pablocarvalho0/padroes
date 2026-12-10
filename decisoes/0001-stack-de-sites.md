# 0001. Stack padrão de sites

- Status: aceita (testada no RondonITA, adotada na mentoria)
- Data: 2026-12-04
- Onde já vale: rondonita, mentoria (site de proposta/indicação)

## Contexto

Os sites feitos à mão em HTML/CSS/JS (ex.: site da Kithara) ficavam com visual limitado e cada
projeto reinventava estrutura.

## Decisão

Astro (estático, sobre Vite) + React em ilhas só onde há interação + TypeScript strict +
Tailwind CSS v4 + shadcn/ui + Motion + Lucide + Fontsource.

Estrutura: `src/data/site.json` (conteúdo, validado por `src/data/schema.ts` com zod),
`src/styles/theme.css` (tokens de tema), `src/layouts/`, `src/pages/`, `src/components/ui`
(shadcn) e `src/components/sections`. `CLAUDE.md` e `README.md` no repo.

## Por quê

Visual melhor, aprender as ferramentas usando, e um molde: site novo = copiar o molde e trocar
tema, `site.json` e seções.

## Consequências

Molde em `pablocarvalho0/site-template`. Site da Kithara pode migrar quando fizer sentido.

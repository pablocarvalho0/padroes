# 0002. Deploy no GitHub Pages com preview de PR

- Status: aceita
- Data: 2026-12-04
- Onde já vale: kithara-site, rondonita, mentoria

## Decisão

- Push na `main` publica na branch `gh-pages` (`https://<dono>.github.io/<repo>/`).
- PR publica em `/<repo>/pr-preview/pr-<N>/` e comenta o link; o preview some quando o PR fecha.
- `SITE_URL` vem do dono do repo e `BASE_PATH` do nome do repo: mudar o repo de org não exige
  mudar código.
- CI em todo PR: ESLint, Prettier, `astro check` + `tsc`, build e Lighthouse mobile ≥ 95.

## Consequências

Os dois fluxos estão em `pablocarvalho0/workflows` como workflows reutilizáveis.

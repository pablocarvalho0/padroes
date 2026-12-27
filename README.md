# padroes

Decisões de arquitetura e regras que valem para **todos** os projetos do Pablo, em qualquer org
(kithara-tech, mentoria-pablo, a futura org da Assíntota e a conta pessoal).

O que se aprende num projeto vira padrão aqui, e os outros projetos herdam.

## Como usar num projeto

No `AGENTS.md` de cada repo, logo no topo (o `CLAUDE.md` fica só com `@AGENTS.md`):

```md
Siga as regras gerais de https://github.com/pablocarvalho0/padroes (CLAUDE-base.md e decisoes/).
Este arquivo só traz o que é específico deste projeto; em conflito, este arquivo vence.
```

## O que tem aqui

- [`NOVO-PROJETO.md`](NOVO-PROJETO.md): **checklist obrigatório antes de criar qualquer projeto**.

- [`CLAUDE-base.md`](CLAUDE-base.md): regras gerais para qualquer sessão do Claude em qualquer repo.
- [`decisoes/`](decisoes/): uma decisão por arquivo (o que, por quê, quando, onde já vale).
- Molde de site: [pablocarvalho0/site-template](https://github.com/pablocarvalho0/site-template).
- CI/CD reutilizável: [pablocarvalho0/workflows](https://github.com/pablocarvalho0/workflows).

## Como registrar algo novo

1. Aprendeu algo num projeto que serviria nos outros? Abra um PR aqui com um arquivo novo em
   `decisoes/` (copie [`decisoes/_modelo.md`](decisoes/_modelo.md)), numerado em sequência.
2. Se a decisão muda o molde ou o CI/CD, abra o PR correspondente em `site-template` ou `workflows`.
3. Decisão substituída não é apagada: marque `Status: substituída por NNNN`.

Este repositório é **público** (é o que permite que repos de orgs diferentes usem o molde e os
workflows). Nada sensível entra aqui: sem dados de clientes, alunos, preços, contratos ou segredos.

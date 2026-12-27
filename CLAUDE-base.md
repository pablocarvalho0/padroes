# Regras gerais (todos os projetos)

Valem em qualquer repo do Pablo. O `AGENTS.md` do projeto pode acrescentar ou contrariar; em
conflito, o do projeto vence. Regras globais de IA do Pablo, que são privadas, vêm antes destas.

## Antes de construir

- Projeto ou repo novo: seguir [`NOVO-PROJETO.md`](NOVO-PROJETO.md) do começo ao fim (onde mora, nome, topics,
  visibilidade, CLAUDE.md, acesso). Não criar repo fora dessas regras.

- Site ou app novo: antes de escrever código, pesquisar e propor arquitetura e tecnologias e
  esperar aprovação. Padrão atual de sites: [decisões 0001 e 0002](decisoes/).
- Ambiente de projeto sempre isolado do resto da máquina (dependências locais ao projeto,
  container ou devcontainer; nada instalado globalmente para um projeto).

## Fluxo

- `main` protegida: tudo por branch + PR, check `ci` passando, histórico linear.
- Todo PR de site gera preview publicado (link comentado no PR).
- Antes do PR: lint, formatação, checagem de tipos e build passando.

## Conteúdo e dados

- Nada falso ou vazio no ar: bloco sem dado real fica comentado como `PENDENTE`, não inventado.
- Conteúdo variável num arquivo de dados validado (ex.: `src/data/site.json` + zod); preço e
  número nunca escritos à mão nas páginas.
- Nunca versionar dados pessoais (alunos, clientes, respostas de formulário), contratos, links
  de convite privados ou segredos. Repo público = tudo é público.

## Interface

- Mobile first (390px), toques ≥ 44px, contraste AA.
- Tema claro sempre por padrão; escuro só como opção num botão no topo (ícone + texto).
- Sem animação de blocos surgindo ao rolar. Animações respeitam `prefers-reduced-motion`.
- Conteúdo nunca nasce escondido no HTML.

## Aprendizado

- Ao fim de uma sessão de código, se algo aprendido serviria em outros projetos, propor um PR em
  [pablocarvalho0/padroes](https://github.com/pablocarvalho0/padroes) (e no molde ou nos workflows, se for o caso).

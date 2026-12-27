# Checklist obrigatório: projeto novo

Passe por aqui **antes** de criar qualquer repositório ou projeto, em qualquer org. Vale para o
Pablo, para quem trabalha com ele e para toda sessão do Claude.

## 1. Onde o repo mora (decida pelo negócio, não pelo código)

| Se o projeto... | Mora em |
| --- | --- |
| é da agência/música ou pode virar trabalho de alguém da Kithara | `kithara-tech`, prefixo `kithara-` |
| é tech para clientes / Assíntota | `kithara-tech`, prefixo `assintota-` (até a Assíntota ter org própria) |
| é de educação (mentoria, materiais, RondonITA, edtech) | `mentoria-pablo` |
| é só do Pablo (perfil, ITA, estudos, fundação compartilhada) | `pablocarvalho0` |

Pergunta de desempate: **se esse negócio for vendido ou ganhar sócio, o repo vai junto?** Se sim,
ele mora na org desse negócio.

## 2. Ao criar

- [ ] Nome curto, minúsculo, com o prefixo do braço quando estiver na `kithara-tech`.
- [ ] Descrição de uma linha.
- [ ] 3 topics: **área** (`kithara`, `assintota`, `educacao`, `ita`, `pessoal`) + **status**
      (`ativo`/`arquivo`) + **tipo** (`site`, `app`, `interno`, `docs`, `bot`, `estudo`).
- [ ] Visibilidade: público só se não houver nada sensível; `*-interno` e apps com dados = privado.
- [ ] `AGENTS.md` com as regras do projeto, começando com:
      `Siga as regras gerais de https://github.com/pablocarvalho0/padroes (CLAUDE-base.md e decisoes/). Em conflito, este arquivo vence.`
- [ ] `CLAUDE.md` só com `@AGENTS.md` (mais o que for específico do Claude).
- [ ] `README.md`: o que é, link do site (se houver), como rodar.
- [ ] Site: começar do `pablocarvalho0/site-template` ("Use this template") e usar os workflows de
      `pablocarvalho0/workflows`. Antes de construir, propor arquitetura e esperar aprovação.
- [ ] `main` protegida (PR + check `ci`), quando o projeto tiver CI.
- [ ] No notebook: clonar dentro da pasta da área (`~/Documents/<area>/...`), ambiente isolado.

## 3. Acesso

- Em toda org, permissão base dos membros = **No permission**.
- Pessoa do time: convidar para a org e dar acesso por **Team** só aos repos que ela precisa.
- Freela pontual: **colaborador externo** só no repo do trabalho.

## 4. Durante a vida do projeto

- Aprendeu algo que serve para outros projetos? **PR aqui no `padroes`** (`decisoes/`), e no
  `workflows`/`site-template` se mudar CI ou molde. Ao fim de uma sessão de código, o Claude propõe.
- Nada sensível em repo público: preço à mão, dado de aluno/cliente, contrato, chave, link privado.

## 5. Parar, mover, encerrar

- Parou: trocar o topic para `arquivo`. Arquivar de verdade só se não tiver site em uso.
- Mover de org: o link do GitHub Pages muda. Antes, planejar o redirecionamento (recriar o nome antigo
  só com páginas que redirecionam) e avisar quem tem o link. Depois, no notebook:
  `git remote set-url origin https://github.com/<org-nova>/<repo>`.

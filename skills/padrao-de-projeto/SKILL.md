---
name: padrao-de-projeto
description: Padrão de pastas e repositórios de projeto - nomes NN.<projeto>.<componente>, o que vai em cada pasta, organização da 00.documentation, proibições na raiz, raiz sem git, .claude/, mídia acima de 50 MB fora do git, referências antes de renomear, registro no index.html do SoftwareHub e onde ficam testes, evidências e checklists. Use ao criar projeto, criar repositório, mover ou renomear pasta, organizar arquivos fora do lugar.
---

# Padrão de projeto (pastas e repositórios)

## Quando usar
Ao criar projeto ou repositório, mover/renomear pasta `NN.*`, criar arquivo de documentação, teste ou evidência, ou achar arquivo fora do lugar.

## Nomes de repositório: `NN.<projeto>.<componente>`
- Tudo minúsculo, separado por ponto, sem espaço, underscore ou maiúscula.
- Ordem padrão: `00` documentation | `01` frontend | `02` backend | `03` admin.frontend | `04` app | `05` landingpage | `06` teste | `07` blog. Componentes extras continuam a numeração (`08.<p>.<componente>`).
- Exemplo (projeto `zaptax`): `00.zaptax.documentation`, `01.zaptax.frontend`, `02.zaptax.backend`, `03.zaptax.admin.frontend`, `04.zaptax.app`, `05.zaptax.landingpage`, `06.zaptax.teste`, `07.zaptax.blog`.
- Pasta local = nome do repositório no GitHub.
- **Cada pasta `NN.*` é um repositório git próprio, PRIVADO no GitHub, com o mesmo nome. A raiz do projeto NÃO é repositório git.**

## O que vai em cada pasta (ordem do usuário 08/12/2026)
- `00.<p>.documentation`: TUDO que não é o produto publicado — blueprints, backlog, laudos, imagens, marketing, roteiros, prints, mídia de referência, scripts avulsos de operação. Organizado em subpastas (`backlog/`, `marketing/`, `imagens/`, `laudos/`, `scripts/`...).
- `01.<p>.frontend` | `02.<p>.backend` | `03.<p>.admin.frontend` | `04.<p>.app` (apps Android/Windows/desktop) | `05.<p>.landingpage` | `06.<p>.teste` (projetos de teste e evidências) | `07.<p>.blog` (posts e projeto do blog).
- Padrão de `01.<p>.frontend/`: `src/`, `angular.json`, `package.json`, `deploy.sh`, `tsconfig*.json`, `Dockerfile`/`nginx.conf`. **Nunca `CLAUDE.md`.**

| Tipo | Local |
|---|---|
| Código-fonte | `01.<p>.frontend`, `02.<p>.backend` etc. |
| Testes E2E/Playwright | `06.<p>.teste/e2e/` |
| Evidência de teste (prints, logs, PASS/FAIL) | `06.<p>.teste/` (o blueprint cita o caminho) |
| Documentação/tutoriais | `00.<p>.documentation/` |
| Blueprint, casos de uso e checklist da atividade | `00.<p>.documentation/backlog/<AAAAMMDD-HHmm>-<atividade>.md` |
| Scripts de deploy | pasta do componente (build) |

A antiga pasta `00.*.documentation/atividades/checklist/<atividade>/` está aposentada: o checklist da atividade fica dentro do blueprint em `backlog/` (skill `checklist-da-atividade`). Nenhum checklist fica na raiz do projeto, do repositório ou da documentação.

## Proibições
- Nunca `e2e/`, `tutoriais/`, `CHECKLIST*`, `*.spec.ts` ou prints numa pasta de código.
- **A raiz do projeto só tem as pastas `NN.<p>.<componente>` e a pasta `.claude/`.** Proibido na raiz: arquivo solto, tar/zip de deploy, `.deploy*`, `.tmp*`, `tmp/`, `test-results/`, `.pytest_cache/`, log, print, mídia.
- Artefato de build/deploy vai em `D:/temp/<projeto>/` e é apagado depois do deploy.
- **Todo projeto tem a pasta `.claude/` na raiz** (configuração do Claude Code). NUNCA crie `CLAUDE.md` no projeto: as regras do projeto vão no `.memory`.
- Arquivo fora do lugar: mova para o lugar certo ANTES de continuar a tarefa.

## Mídia e renomeação
- Mídia grande (> 50 MB: vídeo, .glb, builds) não entra no git: fica em `00.<p>.documentation/midia/` listada no `.gitignore`, ou fora do repositório com o caminho registrado no `.memory`.
- Antes de renomear ou mover uma pasta `NN.*`, procure referências ao caminho antigo (scripts de deploy, tarefas agendadas, `.memory`, automações do CTO) e atualize-as no mesmo passo.

## Mudança de regra comum ou de modelo
- Mudança em skill ou regra comum a todos os agentes (em `_compartilhadas/`) ou troca do modelo/CLI padrão de um tipo de tarefa só é distribuída (`sincronizar.py`) depois do simulado de `D:/PROJETOS/00.AGENTES/_compartilhadas/avaliacao-de-agentes/` rodado antes e depois, sem caso piorado; o resultado vai no blueprint da mudança.

## Registro no SoftwareHub
- Depois de ler o memory, confira se o projeto está em `D:/PROJETOS/softwarehub.com.br/04.softwarehub.app/index.html` (`const DATA = {...}`): `DATA.projects` (incluir se faltar) e `DATA.memories` (incluir a entrada do memory).
- **Projeto novo:** registrar ANTES de começar o desenvolvimento.

## Critério de pronto
Raiz só com `NN.*` e `.claude/`; cada `NN.*` com repositório privado e `.gitignore`; projeto presente em `DATA.projects` e `DATA.memories`.

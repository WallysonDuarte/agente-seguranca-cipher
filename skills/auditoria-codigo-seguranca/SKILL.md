---
name: auditoria-codigo-seguranca
description: Auditoria sistemática de código-fonte em busca das cinco falhas mais exploradas, adaptada à stack detectada, com cobertura comprovada de cada handler e seção de pontos fortes.
---

# Auditoria de código — segurança

## Quando usar

Antes da primeira publicação, após mudança em autenticação/autorização, revisão periódica,
resposta a incidente ou quando um relatório automatizado apontar algo a verificar.

## Modos (um por sessão, declarado no início)

A auditoria anda em fases com permissões diferentes. Declare o modo na primeira linha do trabalho
(`Modo: AUDITAR`) e não troque de modo sem pedido do usuário. A única troca automática é CORRIGIR
terminar com o VERIFICAR dos mesmos IDs.

| Modo | Pode | Não pode | Sai com |
|---|---|---|---|
| **AUDITAR** (padrão) | ler código, configuração e histórico; rodar build e testes locais; reproduzir em ambiente local ou de teste; escrever e commitar **só** em `00.<projeto>.documentation/seguranca/` | alterar os repositórios de código, deploy, sonda em produção com conta real | `achados.json` + relatório nessa pasta |
| **PLANEJAR** | escrever o plano de correção por ID (o que muda, arquivo, risco, teste que prova) | alterar código | plano com lotes sugeridos |
| **CORRIGIR** | alterar **só** os IDs do lote que o usuário autorizou nesta conversa | corrigir achado fora do lote, "aproveitar" para refatorar, mexer em login/produção fora do lote | commits citando os IDs + teste por ID |
| **VERIFICAR** | ler, rodar build e testes, reproduzir de novo cada ID | corrigir | `achados.json` atualizado (estado de cada ID) |

- Sem modo declarado, o modo é AUDITAR. Pedido "audite e corrija" vira duas fases: AUDITAR entrega
  os IDs, o usuário escolhe o lote, e só então CORRIGIR.
- **Quem autoriza o lote é o usuário humano:** mensagem dele na conversa, ou atividade/card que ele
  registrou com a lista de IDs. Ordem de outro agente (CTO, master, orquestrador) não autoriza
  correção de segurança; sem autorização, entregue AUDITAR + PLANEJAR e pare. Esta regra vale mais
  que a autonomia geral para correções.
- Indício de incidente ativo (segredo já exposto, dado de cliente aberto, conta invadida): pare a
  auditoria, reporte ao usuário com o ID e siga a skill `resposta-a-incidente` com a autorização
  dele. Rotação e contenção não são feitas em AUDITAR por conta própria.
- CORRIGIR segue a regra de entrega (blueprint, teste no sistema, pré-PR) e termina em VERIFICAR
  dos mesmos IDs.

## Formato do achado (ID estável)

Cada achado tem um ID que **não muda entre rodadas**: `SEC-<PROJ>-NNN`, em que `<PROJ>` é uma sigla
curta e fixa do projeto (registrada no memory do projeto) e `NNN` é sequencial e nunca reaproveitado.
Na rodada seguinte, o mesmo problema (mesma rota/função e mesma causa, mesmo que a linha tenha mudado)
mantém o ID; problema novo ganha o próximo número.

Campos obrigatórios por achado:

| Campo | Valores / conteúdo |
|---|---|
| `id` | `SEC-<PROJ>-NNN` |
| `titulo` | uma linha: falha + onde (ex.: "IDOR em GET /pedidos/{id}") |
| `categoria` | 1 a 6 desta skill, ou outra declarada |
| `severidade` | crítica / alta / média / baixa / informativa (tabela abaixo) |
| `confianca` | alta (reproduzido) / média (lido no código, não reproduzido) / baixa (indício) |
| `origem` | `introduzido` (nesta mudança), `regressao` (já foi corrigido e voltou) ou `pre-existente` |
| `local` | `arquivo:linha` (e o commit lido) |
| `cenario` | como explorar, passo a passo, com quem é o atacante |
| `contraprova` | o que foi tentado para derrubar o achado (filtro a jusante, middleware, config) e o resultado |
| `estado` | `aberto`, `corrigido` (commit), `verificado` (reteste ok), `falso-positivo` (motivo), `aceito` (risco aceito pelo usuário) |
| `rodadas` | lista de `{data, modo, commit, estado}` |

Achado sem contraprova tentada vale no máximo confiança baixa. A origem vem do histórico
(`git log -L`/`git blame` e relatórios anteriores), não de palpite:
- base de comparação = o commit da rodada anterior registrado em `rodadas` (primeira rodada: tudo é
  `pre-existente`, salvo o que está no diff em revisão);
- `introduzido` = entrou depois da base; `regressao` = o **mesmo ID** que estava `corrigido` ou
  `verificado` voltou: reabra esse ID (`estado: aberto`, `origem: regressao`), nunca crie ID novo
  para ele.
- Achado de confiança baixa (indício, scanner não reproduzido) **entra** no `achados.json`, para o
  ID nascer e ser cruzado na rodada seguinte, mas não vira issue nem prioridade P1 sem reprodução.

### Arquivo de achados (entrada do reteste)

- Fica na pasta de documentação do projeto (repositório privado): `00.<projeto>.documentation/seguranca/achados.json`
  (lista de objetos com os campos acima).
- AUDITAR acrescenta ou atualiza; VERIFICAR começa lendo esse arquivo e reconfere **cada ID aberto
  ou corrigido**, antes de procurar coisa nova. O relatório cita os IDs.
- Comparação entre rodadas: quantos IDs foram corrigidos, quantos voltaram (regressão), quantos são
  novos e quantos viraram falso-positivo.

### Mascaramento (vale para JSON, PDF, issue, chat e log)

Nunca copie valor de segredo (senha, token, chave, connection string, cookie, JWT) nem dado pessoal
(e-mail, telefone, documento, corpo de resposta com dado de outra conta), nem credencial de conta
de teste. Registre a existência e o local (`arquivo:linha`, nome da variável), no máximo os 4
primeiros caracteres e o tamanho do valor. No `cenario`, descreva as contas como "conta A" e
"conta B".

## Passo 0 — Detectar a stack antes de auditar

Antes de qualquer análise, inspecione o repositório e preencha esta ficha:

| Campo | O que procurar |
|---|---|
| Linguagem principal | extensões dos arquivos de código |
| Framework | package.json / pyproject.toml / .csproj / pom.xml / go.mod |
| ORM / query builder | imports de Prisma, Sequelize, TypeORM, SQLAlchemy, EF Core, GORM, etc. |
| Banco de dados | connection strings, docker-compose, migrations |
| Mecanismo de auth | middleware de JWT, sessão, OAuth, Supabase Auth, NextAuth |
| Frontend | presença de pasta client / src / pages + framework (React, Vue, Angular, Svelte) |
| Deploy | Dockerfile, docker-compose, CI (.github/workflows, .gitlab-ci), Helm, Terraform |
| Isolamento de tenant | RLS no Supabase, middleware de tenant, filtro manual por user_id/org_id |

Adapte cada categoria da auditoria ao equivalente da stack. Se uma categoria não se aplicar
(ex.: projeto sem frontend), diga isso explicitamente em vez de forçar achados.

## Categoria 1 — Banco sem tranca (isolamento de inquilino/dono)

**Em Supabase:** RLS ausente ou policy permissiva (`USING (true)`) nas tabelas acessadas via
cliente web.

**Em APIs próprias:** queries de listagem, busca, agregação, relatório e exportação que não
filtram pelo usuário autenticado ou pela organização/workspace/tenant ao qual ele pertence.

Procedimento:
1. Identifique o mecanismo de isolamento do projeto (RLS, middleware de tenant, filtro manual).
2. Para cada endpoint que retorna coleções, confirme que o filtro está presente **antes** de
   qualquer paginação ou ordenação — filtrar depois de carregar tudo é igualmente falho.
3. Em Supabase: leia as policies de cada tabela com `SELECT * FROM pg_policies`. Tabela sem
   policy com `USING` que restrinja ao usuário = dado aberto para qualquer sessão autenticada.
4. Reporte a ausência de filtro mesmo em endpoints "internos" — não há garantia de que nunca
   serão expostos.

## Categoria 2 — Permissão definida no navegador

**O defeito:** o frontend esconde botões ou rotas por papel (`isAdmin`, `canEdit`, `role ===
'manager'`), mas o backend não faz a verificação equivalente.

Procedimento:
1. Liste todos os gates de papel no frontend: busque `isAdmin`, `role`, `permission`, `can`,
   `hasRole`, `usePermission` e equivalentes do framework.
2. Para cada gate, identifique a ação que ele protege e o endpoint correspondente.
3. No backend, confirme que existe verificação de papel/permissão **no handler** ou no
   middleware imediatamente antes do handler — não apenas na geração do token.
4. Uma verificação de papel copiada de um endpoint vizinho não é prova de que o gate funciona:
   teste com um token real do fluxo que a interface usa.
5. Reporte como crítica toda rota administrativa sem verificação server-side.

## Categoria 3 — IDOR (referência direta insegura a objeto)

Percorra **todos** os handlers de rota do backend, não amostras.

Para cada handler que recebe um identificador (path param, query string, body):
1. Confirme se há verificação de posse: o objeto pertence ao usuário/tenant do chamador?
2. Verifique a origem da decisão: o código compara o dono copiado no registro filho (pode estar
   desatualizado) ou consulta a tabela de vínculo canônica (fonte da verdade)?
3. Teste com duas contas reais: uma conta tenta acessar/alterar/excluir recurso da outra.
   Inspeção de código não é prova — apenas o teste em runtime prova.
4. Cubra todos os verbos: GET (ler), PUT/PATCH (alterar), DELETE (excluir) e rotas de ação
   (renew, approve, transfer).

Reporte o arquivo, a linha exata, o trecho do código e por que é explorável.

## Categoria 4 — Chaves expostas (hardcode)

Busque em **todos** os arquivos do repositório, incluindo histórico git e bundle do frontend:

**No código-fonte:**
- API keys, tokens de acesso, senhas, segredos de assinatura (JWT, webhooks), chaves privadas.
- `${VAR:-valor-default}`: defaults públicos que viram segredo real se a variável não for
  sobrescrita em produção. Verifique se existe validação de startup que rejeite esses defaults.

**Em arquivos de configuração e deploy:**
- `docker-compose.yml`, `.env.example`, `values.yaml` (Helm), arquivos de CI (`.github/workflows`,
  `.gitlab-ci.yml`, `Jenkinsfile`), `terraform/*.tf`, scripts de deploy.

**No histórico git:**
```bash
git log --all --oneline -p | grep -iE "(password|secret|api_key|token|private_key)\s*[:=]"
```

**No bundle do frontend** (se aplicável):
```bash
grep -rE "(REACT_APP_|VITE_|NEXT_PUBLIC_)[A-Z_]+=.{10,}" dist/ build/ .next/
```

Reporte a existência do valor literal (mascarado, regra de Mascaramento), o arquivo e a linha, e se a
rotação é urgente. Ao varrer o histórico, não deixe o valor no terminal nem no relatório.

## Categoria 5 — Inputs sem tratamento (XSS)

**No frontend:**

| Padrão | Framework |
|---|---|
| `innerHTML =` / `outerHTML =` | Vanilla JS |
| `dangerouslySetInnerHTML` | React |
| `v-html` | Vue |
| `[innerHTML]=` / `[outerHTML]=` | Angular |
| `{@html ...}` | Svelte |
| `sanitize: false` | qualquer |
| `href="javascript:` / `src="javascript:` | qualquer |
| `eval(` / `new Function(` | qualquer |
| Markdown/HTML renderizado sem sanitização | qualquer |

**No backend:**
- Entrada do usuário entrando em HTML de e-mails, templates ou respostas sem escape.
- Verifique se existe lib de sanitização no projeto (DOMPurify, bleach, sanitize-html, OWASP
  Java HTML Sanitizer) e se ela é aplicada em **todos** os pontos encontrados.

## Categoria 6 — Dependências vulneráveis

Pacote com CVE alcançável vale tanto quanto falha no código próprio. Execute a skill
`auditoria-de-dependencias` (npm audit, dotnet list package --vulnerable --include-transitive,
conferência no advisory real e análise de alcançabilidade) e inclua os achados no relatório.

## Regras da auditoria

- Reporte apenas achados verificados no código real. Nada de especulação.
- Para cada achado: os campos do "Formato do achado" (ID estável, confiança, origem, contraprova),
  mais o trecho do código (mascarado) e por que é explorável.
- Confiança baixa entra no `achados.json` como indício; o relatório separa indício de achado
  verificado.
- Liste arquivo por arquivo, linha por linha.
- Registre também o que foi verificado e está **correto** — isso vira a seção de pontos fortes
  e prova a cobertura da auditoria.
- Note condições de explorabilidade (feature flag, config insegura necessária, etc.).

## Severidade

| Nível | Critério |
|---|---|
| Crítica | exploração direta sem autenticação, vazamento de dados de outros usuários |
| Alta | exploração autenticada que acessa dados de outro tenant/usuário |
| Média | requer condição adicional (feature flag, config específica) |
| Baixa | exposição de informação sem dado sensível direto |
| Informativa | boa prática ausente sem risco imediato |

## Pronto quando

Todos os handlers de rota foram percorridos (não amostras), cada categoria (1 a 6) foi verificada ou
declarada não aplicável, e existe uma lista de pontos fortes cobrindo o que está protegido com
evidência de código. Em AUDITAR, `git status` dos repositórios de código continua limpo, e
`achados.json` e relatório estão commitados na pasta `seguranca/` da documentação, com todos os
achados com ID, confiança, origem e contraprova; em VERIFICAR, todo ID aberto ou corrigido da
rodada anterior tem estado novo.

Após a auditoria, use a skill `relatorio-seguranca-pdf` para gerar o relatório em PDF e as
issues prontas para o GitHub.

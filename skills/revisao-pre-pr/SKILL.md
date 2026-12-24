---
name: revisao-pre-pr
description: Revisão obrigatória antes de commit final, PR ou entrega, feita por subagente com contexto novo, usando lentes escolhidas pelo risco do diff. Somente leitura.
---

# Revisão pré-PR por lentes

Origem das lentes: adaptadas de LeonardoPokrewecky/claude-code-setup (licença MIT, ver LICENSE-lentes-MIT.txt).

## Quando usar

Sempre, antes do commit final, de abrir/atualizar PR ou de declarar entrega (passo 3 da REGRA OBRIGATÓRIA DE ENTREGA).

## Procedimento

1. **Alvo congelado:** o diff completo da atividade (`git diff <base>...HEAD`, nunca só o `--stat`) e o pedido original (card, mensagem, blueprint). Antes de chamar o revisor, registre os SHAs: a base é o ponto de bifurcação, `git merge-base <ramo-destino> HEAD` (assim `..` e `...` dão o mesmo diff), e o head é `git rev-parse HEAD`. Com mudança não commitada (inclusive arquivo não rastreado), faça um commit temporário ou gere o snapshot com `git add -A` seguido de `git stash create` e use esse SHA como head; a pasta de trabalho não muda, mas o índice passa a conter tudo, então confira `git status` antes do commit real. Se o `stash create` não imprimir nada, não havia mudança: use `git rev-parse HEAD`. O revisor revisa exatamente esse par, e o relatório começa com `Revisei <base>..<head>`. Qualquer commit ou edição depois desse head volta para revisão, salvo quando o conteúdo é o mesmo: se `git rev-parse <head>^{tree}` for igual a `git rev-parse HEAD^{tree}`, o commit real já está coberto.
2. **Subagente com contexto novo:** passe ao revisor só o alvo, o pedido e o caminho desta skill. Não passe a sua conclusão ("está pronto", "só falta revisar"): ele tem de chegar sozinho. Na CLI sem subagente, faça uma segunda passada dedicada, sem editar nada enquanto revisa.
3. **Escolher as lentes pelo que aparece no diff** (nunca todas por padrão). Os arquivos das lentes ficam em `D:/PROJETOS/00.AGENTES/_compartilhadas/revisao-pre-pr/lentes/` (cópia também em `skills/revisao-pre-pr/lentes/` de cada agente); o revisor lê só os arquivos das lentes escolhidas:

| Lente | Gatilho no diff |
|---|---|
| `lentes/qualidade.md` | qualquer lógica alterada (sempre que houver código de produção) |
| `lentes/testes.md` | código de produção alterado |
| `lentes/seguranca.md` | autenticação/autorização, entrada de usuário, consulta a banco, upload, segredos/config, CORS, endpoint novo |
| `lentes/lgpd.md` | dado pessoal, formulário, log, integração que envia dados |
| `lentes/contrato.md` | DTO, rota, controller, serviço HTTP do frontend |
| `lentes/banco.md` | migration, schema, índice, script de dados |
| `lentes/integracoes.md` | HTTP externo, webhook, fila, job |
| `lentes/performance.md` | laço sobre coleção grande, consulta em laço, renderização, cache |
| `lentes/interface.md` | template, estilo ou componente visual |
| `lentes/a11y.md` | elemento interativo, formulário, modal ou navegação novos |
| `lentes/arquitetura.md` | projeto/módulo novo, referência entre camadas, interface pública nova |
| `lentes/deps.md` | só quando houver dependência nova ou atualizada |

   Mostrar a seleção numa linha: `Lentes: qualidade, testes, contrato (motivo: ...)`.
4. **Build de verdade, não leitura:** o revisor compila a branch e o merge simulado com o destino (worktree fora do repositório; se um projeto referencia outro por caminho relativo, a última pasta da worktree precisa ter o nome do repositório, senão o build compila o checkout principal e passa sem ter compilado a branch). Erro de compilação é sempre ALTA.
5. **Conferir o pedido:** cada item do pedido/card está atendido? Requisito não atendido é achado ALTA.
6. **Refutar antes de reportar:** para cada achado, tentar derrubar (alcançável? pré-existente na base? neutralizado a jusante?) e marcar `confirmado` ou `plausível`.
7. **Cenário concreto de falha:** todo achado diz qual entrada, estado ou sequência faz o código falhar (ex.: "`GET /pedidos/42` com o token do usuário B devolve o pedido do usuário A"). Achado sem cenário é palpite: entra no máximo como BAIXA. Em erro de build, o cenário é a saída do build; em requisito não atendido, é "o pedido diz X e o diff não faz X" (esses continuam ALTA). Descartar um achado como falso positivo também exige cenário: reproduza antes de descartar.

## Saída do revisor

Primeira linha: `Revisei <base>..<head>`. Depois, um achado por linha: `[ALTA|MÉDIA|BAIXA] caminho:linha — problema — cenário que falha — por que importa — correção sugerida (confirmado|plausível)`, do mais grave ao menos grave. Sem achados: "sem achados". Terminar com **"Lentes não aplicadas:"** (e por quê) e **"Não verifiquei:"**.

## Depois da revisão

Corrigir todo achado ALTA e MÉDIA confirmado, rodar de novo build e teste no sistema, e registrar no blueprint: SHAs revisados, lentes usadas, achados, o que foi corrigido e o que ficou (com motivo). Revisão automática não é aprovação: quem aprova é uma pessoa.

**Condição de parada (definida antes de começar):** a revisão termina quando não houver achado ALTA ou MÉDIA confirmado no head mais recente. Depois das correções, a nova rodada revisa o diff das correções (`<head anterior>..<head novo>`) com as mesmas lentes, mas o build do passo 4 e a conferência do pedido do passo 5 são sempre do head completo; rodada extra completa só se a correção trouxer risco novo (outro arquivo, outra camada, outra lente). Se a mesma falha voltar em duas rodadas seguidas, pare o laço e escale para uma pessoa com o cenário que falha, em vez de repetir.

## REGRA OBRIGATÓRIA DE IDENTIFICAÇÃO DA RESPOSTA (ordem do usuário 17/12/2026, vale para TODO agente e TODA resposta)
Toda resposta, de qualquer agente e em qualquer CLI, começa OBRIGATORIAMENTE com uma linha no formato `[<MODELO> · DD/MM/AAAA HH:MM]`, por exemplo `[SONNET 4.6 · 17/12/2026 12:30]`, `[GPT-5.6 · 17/12/2026 12:30]` ou `[OPUS 5.5 · 17/12/2026 12:30]`.
- **Modelo:** o nome real do modelo que está respondendo (o que aparece na CLI ou no seu contexto), nunca um nome inventado.
- **Data e hora:** do relógio do sistema no momento da resposta (rode `date '+%d/%m/%Y %H:%M'` ou `Get-Date -Format 'dd/MM/yyyy HH:mm'`); nunca estime nem invente o horário.
- Vale para relatório final, pergunta, bloqueio, resposta curta e resposta a outro agente ou ao CTO. Resposta sem essa linha está fora do padrão.

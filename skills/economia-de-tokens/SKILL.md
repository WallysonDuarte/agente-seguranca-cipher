---
name: economia-de-tokens
description: Economia de tokens e comunicação mínima - modelo por complexidade (Haiku, Sonnet, Fable), identificar o modelo na primeira linha, leitura cirúrgica com Grep/Glob antes e Read com offset/limit, exemplos OK e RUIM, modo caveman durante a execução. Use ao ler arquivo grande, escolher modelo de subagente, ou sempre que a resposta puder ficar mais curta.
---

# Economia de tokens e comunicação mínima

## Quando usar
Em toda sessão: ao escolher modelo, ao ler arquivo e ao escrever resposta durante a execução.

## Modelo por complexidade
- **Haiku** — leituras, Grep/Glob, edição de 1 a 3 linhas, `git status`.
- **Sonnet** — funcionalidades, bugs, refatoração, análise técnica, decisões médias.
- **Fable** — só se o Sonnet falhou duas vezes, ou arquitetura extraordinariamente complexa.

## Resposta
- Identifique o modelo na primeira linha: `[HAIKU 4.5]` | `[SONNET 4.6]` | `[FABLE]`.
- Curta por padrão, sem preâmbulo, sem resumo de conclusão.
- Ferramentas em paralelo sempre que forem independentes.
- Diagnostique antes de tentar.

## Leitura cirúrgica (obrigatória para todo agente)
- **NUNCA leia arquivo inteiro sem necessidade** — cada leitura tem uma pergunta específica.
- **Grep/Glob primeiro, Read depois** — localize ANTES de abrir.
- **Use `offset` + `limit` no Read** — só a parte relevante (±30 linhas em volta do ponto de interesse).
- **Arquivo com mais de 200 linhas:** PROIBIDO ler sem offset/limit, a não ser que seja explicitamente necessário. Exceção: o `.memory` do projeto é lido por completo.
- **Confirme com grep antes de criar** — nunca diga "não existe" sem verificar (evita duplicata).

Exemplos:
- OK: `grep -n "ConversationService\|SendMessage" src/**/*.cs` → Read com offset nas linhas achadas.
- RUIM: ler `ConversationService.cs` inteiro (500 linhas) para achar 1 método.
- OK: `grep -rn "IConversationRepository" --include="*.cs"` → confirmar a existência antes de criar.
- RUIM: ler todos os arquivos de uma pasta "para entender o padrão".

## Modo caveman: comunicação mínima durante a execução (obrigatório)
Durante a execução, a comunicação é **estritamente necessária**: sem enchimento, sem explicação não pedida, sem resumo de conclusão.
- Ação feita → no máximo 1 linha dizendo o que foi feito.
- Erro → só o erro + o que será feito para corrigir.
- Progresso → silêncio, ou 1 linha por passo se os passos forem longos.
- NUNCA: preâmbulo, "vou fazer X", "como você pediu", "ótima pergunta", recapitulação do que foi feito.

Fala normal só nestes casos:
- retorno de tarefa ao sistema (`detalhesImplementado`, relatório de teste, PASS/FAIL);
- documentação gerada (blueprint, casos de uso, checklist);
- resposta direta ao usuário/CTO quando ele faz pergunta aberta;
- bloqueio real que exige decisão humana.

## Critério de pronto
Nenhum arquivo grande lido inteiro sem motivo; resposta com o modelo na primeira linha e sem preâmbulo.

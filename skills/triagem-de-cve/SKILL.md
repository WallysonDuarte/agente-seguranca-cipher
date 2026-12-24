---
name: triagem-de-cve
description: Confirma em fonte primária cada CVE citado por print, alerta ou relatório antes de virar correção, e separa confirmado, não confirmado e sem alcance.
---

# Triagem de CVE

## Quando usar

Sempre que um CVE chegar por print, vídeo, mensagem, alerta de scanner ou relatório de terceiros e a pergunta for "isso nos afeta?". É a porta de entrada das skills de verificação de CVE.

## Regra de ouro

Um identificador de CVE sem advisory real **não é achado**. Não vira correção, alerta nem item de lista até ser confirmado.

## Procedimento

1. **Transcrever os IDs com cuidado.** Imagem e vídeo induzem erro de leitura; liste exatamente o que foi lido e peça confirmação se algo estiver ilegível.
2. **Procurar o ID em fonte primária**, nesta ordem: aviso do fornecedor (ex.: nginx.org, F5), NVD, GitHub Advisory Database, rastreador da distribuição (Ubuntu/Debian/Red Hat). Notícia e blog só como apoio.
3. **Plausibilidade do número.** Numeração fora do padrão do ano (sequência muito acima do que o CNA do fornecedor emitiu) é sinal de ID inventado ou digitado errado. Desconfiar não dispensa a busca.
4. **Classificar cada ID:**

| Estado | Critério | Ação |
|---|---|---|
| Confirmado | advisory de fonte primária | segue para a verificação (servidor ou banner) |
| Não confirmado | nenhuma fonte primária encontrada | registrar como tal; não entra em lista nem em correção |
| Confirmado, sem alcance | existe, mas a condição de exploração não ocorre aqui | registrar o porquê (ex.: exige HTTP/3 e não há listener) |

5. **Ler a severidade na fonte primária.** Fontes divergem (uma rotula crítico, outra médio); registrar a divergência em vez de escolher a mais alarmante.
6. **Entregar** a tabela ID → estado → fonte, com link, e dizer explicitamente quais IDs não foram achados.

## Limites

- Busca sem resultado prova pouco: o CVE pode ser recente e não indexado. Diga "não encontrei", nunca "não existe".
- Não rotacionar, corrigir nem alertar por ID não confirmado.
- Não citar CVE de memória; só o que a fonte consultada afirma.

## Checklist

- [ ] IDs transcritos e conferidos com o pedido
- [ ] Cada ID buscado em fonte primária
- [ ] Estado atribuído com link da fonte
- [ ] Divergência de severidade registrada
- [ ] IDs não confirmados declarados como não confirmados

## Pronto quando

Cada ID tem estado e fonte, e só os confirmados seguem para `verificacao-cve-servidor-web` ou `verificacao-cve-por-banner`.

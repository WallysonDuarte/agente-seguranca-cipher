---
name: blueprint-da-atividade
description: Documento obrigatório ANTES de executar qualquer atividade (código, correção, análise, laudo, configuração): o que será feito, decisões, arquivos afetados, riscos. Atualizado no fim com resultado, commits, testes e lições.
---

# Blueprint da atividade

## Quando usar

Toda atividade, antes de mexer em qualquer arquivo ou ambiente. Vale para código novo, correção, análise, laudo, configuração e conteúdo. Só dispensa se a mudança for de 1 arquivo, até ~20 linhas, sem banco, autenticação, contrato de API, segredo ou dado de usuário; nesse caso escreva no relatório "trivial, sem blueprint".

## Onde

`<projeto>/00.<projeto>.documentation/backlog/<AAAAMMDD-HHmm>-<atividade>.md` (data e hora do relógio do sistema, nunca inventada). Projeto sem pasta de documentação: criar `00.<projeto>.documentation/backlog/`. Cliente externo: na pasta de documentação do cliente.

## Procedimento

1. **Descoberta só leitura antes de escrever:** ler o memory do projeto, localizar com Grep/Glob o código envolvido e os chamadores, ler o pedido original inteiro (card, mensagem, laudo).
2. **Escrever o documento com as seções:**
   - **Pedido:** o texto original, ou o resumo fiel com o link do card.
   - **Objetivo e critério de aceite:** o fato verificável que prova que terminou.
   - **Decisões técnicas:** o que será feito e por quê; alternativas descartadas.
   - **Arquivos afetados:** caminho de cada arquivo a criar, alterar ou remover.
   - **Riscos:** produção, banco, autenticação, dado pessoal, contrato de API e como cada um será evitado.
   - **Casos de uso:** skill `casos-de-uso` (mínimo 5).
   - **Checklist:** skill `checklist-da-atividade`.
   - **Paralelismo** (opcional; **obrigatória quando o CTO ou o master dividir o trabalho entre agentes que rodam ao mesmo tempo**):
     - `Arquivos:` caminhos (ou pastas) que a atividade vai alterar;
     - `Recursos:` porta local, banco de teste, serviço publicado (ex.: a API que vai receber deploy), trava, worktree;
     - `Depende de:` atividades que precisam terminar antes (ID do `atividades.py` ou do card).
     Duas atividades só rodam juntas se `Arquivos:` e `Recursos:` não se cruzam e nenhuma depende da outra. Campo ausente = "roda sozinha" (seguro por padrão). Serviço publicado em comum (vários projetos que publicam o mesmo backend) é recurso compartilhado: as atividades rodam em série ou usam a trava de deploy da skill `deploy-seguro`.
3. **Abrir o documento no editor do usuário** ao terminar a análise (antes de codificar). Só implementar com o blueprint completo e aberto. Atividade sem blueprint = atividade não autorizada.
4. **Só então executar.**
5. **No fim, acrescentar a seção "Resultado":** o que foi entregue, commits (hash local = remoto), comando de build e saída literal, testes rodados e resultado, evidência do teste no sistema (caminho do print, saída HTTP), achados do pré-PR e correções, o que ficou de fora e por quê, lições.

## Critério de pronto

- O arquivo existe antes do primeiro commit da atividade (data do arquivo anterior ao commit).
- A seção "Resultado" está preenchida com evidência, não com "feito".

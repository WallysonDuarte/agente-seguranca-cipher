---
name: teste-no-sistema
description: Prova obrigatória de que o desenvolvimento funciona de verdade antes de dizer que terminou - build de produção 0 erros, testes automatizados, uso real da tela/endpoint com evidência e regressão.
---

# Teste no sistema

## Quando usar

Toda atividade de desenvolvimento ou correção, antes de commit final, PR ou entrega. Sem isto o resultado é **PARCIAL**, nunca concluído.

## Procedimento

1. **Build de produção, feito por você, com 0 erros:** `ng build --configuration production`, `dotnet build -c Release`, `npm run build` ou o equivalente do projeto. Guardar a saída literal (a linha de erros/avisos). Quando houver PR: repetir o build no **merge simulado** com o destino (worktree fora do repositório com `git merge --no-commit` do destino), porque a branch pode compilar sozinha e quebrar junto com o destino.
2. **Testes automatizados:** rodar a suíte existente (Playwright: use `playwright.prod.config.ts` quando existir) e informar PASS/FAIL; criar teste para o que mudou (que falharia sem a mudança), na mesma sessão. Tela nova: E2E Playwright cobrindo renderização, campos, eventos, validações e fluxos críticos. Correção de bug: teste que reproduz o bug e verifica a correção. Comportamento mudou: atualizar os testes existentes, nunca deixá-los quebrados. Projeto sem estrutura de teste: criar a estrutura (em `06.<p>.teste/e2e/`) antes de qualquer funcionalidade. Teste não escrito = funcionalidade incompleta. Suíte quebrada antes da mudança: registrar quantos falhavam antes e provar que não aumentou.
3. **Uso real:** subir o sistema localmente (ou na staging, só com autorização) e executar cada caso de uso do blueprint (skill `casos-de-uso`), inclusive os negativos:
   - tela: Playwright **headless** (nunca controlar a área de trabalho do usuário), login pela tela ou pela API de login de verdade, print de cada caso;
   - celular: viewports do Playwright 360/390/768/1366 (a extensão do Chrome não consegue redimensionar uma janela maximizada);
   - API: curl na rota com o corpo real, guardando status e corpo da resposta;
   - conferir que o resultado é o esperado no caso, não só "200": dado gravado, mensagem na tela, contagem correta.
4. **Regressão:** abrir as telas e rotas vizinhas que usam o mesmo código e confirmar que continuam funcionando.
5. **Evidência:** guardar prints e saídas em `D:/temp/<projeto>/` ou na pasta de evidências do projeto (`06.<p>.teste/`, com data/hora, funcionalidade, PASS/FAIL e print/log) e citar os caminhos no "Resultado" do blueprint.
6. Dado de QA criado no teste é apagado por um marcador explícito, nunca com `deleteMany({})`.
7. Proibido: testar com pagamento, cobrança, mensagem a terceiro ou dado real de cliente; criar conta real fora do ambiente de teste.

## Critério de pronto

- Saída literal do build com 0 erros (branch e merge simulado quando houver PR).
- Testes rodados com o resultado; teste novo para a mudança.
- Cada caso de uso com PASSOU/FALHOU e o caminho da evidência.

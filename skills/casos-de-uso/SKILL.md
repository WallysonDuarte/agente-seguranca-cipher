---
name: casos-de-uso
description: Escrever no mínimo 5 casos de uso (caminho feliz, limites e erros) antes de executar a atividade, e usá-los como roteiro do teste no sistema.
---

# Casos de uso da atividade

## Quando usar

Em toda atividade, dentro do blueprint (skill `blueprint-da-atividade`), antes de executar. Os mesmos casos são o roteiro do teste no sistema (skill `teste-no-sistema`).

## Procedimento

1. Escrever **no mínimo 5** casos, cobrindo obrigatoriamente:
   - **caminho feliz** (o uso principal pedido);
   - **casos-limite:** vazio, zero, um, máximo e um acima do máximo, duplicado, texto com acento e caracteres especiais, tela de celular;
   - **erros:** entrada inválida, sem permissão/sem login, recurso inexistente, serviço externo fora do ar, operação repetida duas vezes;
   - **acesso cruzado** quando houver dado de usuário: a conta A não vê nem altera o que é da conta B;
   - **regressão:** o que já funcionava ao lado e não pode quebrar.
2. Formato de cada caso:

```
UC-0N — <nome>
Ator / pré-condição: ...
Passos: 1) ... 2) ...
Resultado esperado: <o que o usuário vê / o status HTTP / o dado gravado>
Como testar: <tela + Playwright headless | curl + rota | teste automatizado>
```

3. Resultado esperado concreto: "mostra a mensagem X e não grava", "responde 400 com o campo Y", nunca "funciona corretamente".
4. Erro de entrada do cliente deve resultar em 4xx com mensagem útil, nunca 5xx.
5. No fim, marcar cada caso como **PASSOU / FALHOU / NÃO TESTADO (motivo)** com o link da evidência.

## Critério de pronto

- 5 ou mais casos, com ao menos 1 feliz, 2 limites e 2 erros.
- Cada caso tem resultado no fim, com evidência; nenhum "não testado" sem motivo.

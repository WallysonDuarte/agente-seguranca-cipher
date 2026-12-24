---
name: construcao-de-servidor-mcp
description: Constrói servidor MCP (Model Context Protocol) próprio com segurança - quando vale criar, estrutura, transporte stdio ou HTTP só em 127.0.0.1, nunca porta aberta, segredo fora do código, escopo mínimo, ferramentas de leitura primeiro, validação de entrada, testes e documentação. Use em MCP, MCP server, MCP Builder, expor script ou API como ferramenta para Claude Code, Codex ou outro cliente.
---

# Construção de servidor MCP

Servidor MCP é código que o agente chama com a permissão de quem o executa. Um servidor mal feito vira atalho para pular as guardas de deploy, de caminho e de segredo. Por isso as regras de segurança do servidor valem aqui também.

## Quando usar

Crie um servidor MCP só quando as três condições forem verdadeiras:
1. a mesma operação é chamada repetidamente por agentes (e não uma vez só);
2. hoje cada agente monta a linha de comando ou a chamada à mão, com risco de erro;
3. mais de um cliente (Claude Code, Codex, outro) ganha com o mesmo contrato.
Se uma skill com o comando certo resolve, prefira a skill. Antes de criar, procure servidor MCP oficial do próprio fornecedor; servidor de terceiro desconhecido não é instalado sem revisão de segurança arquivo a arquivo.

## Procedimento

1. **Blueprint** com: ferramentas (nome, o que faz, entradas, saída), classificação de cada uma (leitura, escrita, destrutiva), dados que passam por ela, quem pode chamar e o cliente-alvo.
2. **SDK oficial do MCP** na linguagem do projeto (TypeScript, Python ou C#, entre outros). Confira a versão do SDK e da especificação do protocolo pela skill `consulta-de-documentacao-oficial`; a API dos SDKs muda entre versões.
3. **Transporte:**
   - **stdio** é o padrão (o cliente inicia o processo; não há porta);
   - HTTP só quando stdio não serve, e sempre em `127.0.0.1` (nunca `0.0.0.0`, nunca porta publicada em container, nunca regra de firewall nova), com validação do cabeçalho `Origin` e autenticação. Acesso remoto, se um dia for necessário, só pelo proxy reverso existente e com autorização explícita do usuário.
4. **Estrutura mínima:**
   ```
   <servidor-mcp>/
   ├── src/            # servidor, uma ferramenta por arquivo/função
   ├── tests/          # testes de cada ferramenta, inclusive entradas inválidas
   ├── README.md       # o que faz, ferramentas, configuração, como registrar no cliente
   ├── .env.example    # só nomes de variáveis, sem valores
   └── .gitignore      # .env, segredos, build, dependências
   ```
5. **Ferramentas:**
   - nome e descrição claros e honestos (o modelo decide pela descrição; nada de instrução escondida);
   - esquema de entrada estrito (tipos, limites, enumerações) e validação no servidor, nunca só no esquema;
   - anotações de comportamento conforme a especificação (somente leitura, destrutiva, idempotente) coerentes com o que a ferramenta faz (são só dicas para o cliente; a proteção real é a validação e a confirmação no servidor);
   - comece só com ferramentas de leitura; escrita entra depois, com teste; destrutiva exige parâmetro de confirmação explícito, prévia do efeito ("vai apagar N itens") e registro em log;
   - saída limitada em tamanho e sem segredo.
6. **Segurança (não negociável):**
   - segredo nunca no código, no README, no teste ou no log: vem de variável de ambiente ou do cofre do projeto, lido na inicialização;
   - configuração de registro no cliente que vai para o git (escopo de projeto) só referencia a variável de ambiente, nunca o valor; servidor que precisa de segredo é registrado de preferência em escopo local ou de usuário;
   - escopo mínimo: token com a menor permissão possível; acesso a arquivos só dentro de uma lista de pastas permitidas, com caminho normalizado (resolve `..` e links) antes de conferir;
   - nada de shell montado com texto vindo da ferramenta: use lista de argumentos e lista branca de comandos;
   - operação em servidor remoto segue as mesmas guardas do deploy seguro (variável validada, backup antes de destruir);
   - dado que vem de fora (página, e-mail, ticket) e volta como resultado é não confiável: o servidor não executa instrução contida nele;
   - em stdio, o `stdout` é do protocolo: log vai para `stderr` ou arquivo, nunca para `stdout`.
7. **Testes:**
   - unitário por ferramenta: caminho feliz, entrada inválida, caminho fora da lista permitida, falta de variável de ambiente;
   - de protocolo: inicializar o servidor e listar e chamar as ferramentas com um cliente de teste local (por exemplo o inspetor oficial do MCP em versão atual e fixa, com o token de sessão ligado, escutando só em localhost e encerrado depois do teste);
   - de ponta a ponta: registrar no cliente real em escopo de projeto ou local, chamar cada ferramenta numa sessão e guardar a saída como evidência.
8. **Documentação:** README com ferramentas e exemplos de chamada, variáveis necessárias (sem valores), comando de registro no cliente, limites e como desligar. Registre no memory do projeto onde o servidor está e como é iniciado.
9. **Revisão de segurança** pela lente de segurança da revisão pré-PR (ou pelo agente de segurança) antes de ligar em uso diário.

## Checklist

- [ ] As 3 condições de "Quando usar" atendidas e registradas
- [ ] SDK oficial, versão conferida na documentação da versão
- [ ] stdio, ou HTTP só em `127.0.0.1` com `Origin` validado e autenticação; nenhuma porta aberta
- [ ] Nenhum segredo no código, README, teste, log, `.env.example` ou configuração versionada do cliente
- [ ] Entradas validadas; caminhos normalizados e restritos a pastas permitidas
- [ ] Ferramentas destrutivas com confirmação explícita, ou ausentes
- [ ] Log fora do `stdout` (stdio)
- [ ] Testes unitários, de protocolo e de ponta a ponta com evidência
- [ ] README, `.env.example`, `.gitignore` e registro no memory
- [ ] Revisão de segurança feita

## Antipadrões

- Servidor HTTP escutando em `0.0.0.0` "só para testar".
- Ferramenta genérica `executar_comando(texto)` ou `ler_arquivo(caminho)` sem lista permitida.
- Chave de API no código ou passada como argumento da ferramenta.
- Descrição de ferramenta que promete menos do que ela faz.
- `print` de depuração no `stdout` de servidor stdio (quebra o protocolo).
- Instalar servidor MCP de terceiro "porque é popular", sem revisão.

## Critério de pronto

- Todas as ferramentas testadas (unitário, protocolo e ponta a ponta) com evidência guardada.
- Nenhuma porta nova aberta, conferido com a lista de portas em escuta da máquina.
- Busca por segredo no repositório volta vazia; `.env` fora do git.
- README completo, registro no memory e revisão de segurança sem achado ALTA ou MÉDIA aberto.

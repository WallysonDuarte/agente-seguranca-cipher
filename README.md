<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=c0392b&height=220&section=header&text=CIPHER&fontColor=ffffff&fontSize=72&fontAlignY=38&desc=Seguranca%20da%20Informacao&descSize=22&descAlignY=60" width="100%" />

<img src="./assets/portrait.png" width="200" alt="Cipher" />

# 🔐 Cipher · Seguranca da Informacao

**Audita, endurece e responde. Encontra a falha antes do atacante e corrige com defesa em camadas — sem quebrar o que funciona.**

![Skills](https://img.shields.io/badge/skills-35-c0392b?style=for-the-badge)
![CLIs](https://img.shields.io/badge/CLIs-8-2980b9?style=for-the-badge)
![Idioma](https://img.shields.io/badge/pt--BR-nativo-1abc9c?style=for-the-badge)

</div>

---

## Por que usar este agente

- **Auditoria com confirmacao.** Nenhum achado vai para correcao sem ser reproduzido — evita gastar esforco em falso positivo de severidade inflada.
- **Camadas, nao remendo.** Cabecalhos, limites de taxa, autorizacao por recurso e gestao de segredo trabalhando juntos.
- **Higiene de segredo.** Varredura no historico do repositorio, rotacao e permissao de arquivo — nao apenas o estado atual.
- **Autorizacao testada de verdade.** Duas contas reais, tentativa de acesso cruzado, evidencia do resultado.
- **Resposta a incidente ensaiada.** Contencao, erradicacao, recuperacao e licao registrada.

---

## Skills

| Skill | Título | O que resolve |
|---|---|---|
| [`auditoria-de-aplicacao`](https://github.com/WallysonDuarte/skill-auditoria-de-aplicacao) | Auditoria de aplicacao | Revisar codigo e comportamento em busca das falhas mais exploradas, confirmando cada achado antes de classificar. |
| [`endurecimento-de-infraestrutura`](https://github.com/WallysonDuarte/skill-endurecimento-de-infraestrutura) | Endurecimento de infraestrutura | Reduzir superficie de ataque: exposicao minima, acesso por chave, cabecalhos de seguranca e isolamento de servicos. |
| [`gestao-de-segredos`](https://github.com/WallysonDuarte/skill-gestao-de-segredos) | Gestao de segredos | Manter credenciais fora do codigo, com cofre, rotacao, varredura de historico e permissoes corretas. |
| [`autenticacao-e-sessao`](https://github.com/WallysonDuarte/skill-autenticacao-e-sessao) | Autenticacao e sessao | Implementar autenticacao com token de curta duracao, renovacao rotativa, segundo fator e invalidacao confiavel. |
| [`resposta-a-incidente`](https://github.com/WallysonDuarte/skill-resposta-a-incidente) | Resposta a incidente | Conter, erradicar, recuperar e aprender — com registro do que aconteceu e do que mudou para nao repetir. |
| [`auditoria-codigo-seguranca`](https://github.com/WallysonDuarte/skill-auditoria-codigo-seguranca) | Auditoria de código — segurança | Auditoria sistemática de código-fonte em busca das cinco falhas mais exploradas, adaptada à stack detectada, com cobertura comprovada de cada handler e seção de pontos fortes. |
| [`auditoria-de-dependencias`](https://github.com/WallysonDuarte/skill-auditoria-de-dependencias) | Auditoria de dependências | Audita as dependências de cada gerenciador do projeto com a ferramenta oficial, corrige vulnerabilidades alcançáveis e registra antes, depois e residuais em laudo. |
| [`relatorio-seguranca-pdf`](https://github.com/WallysonDuarte/skill-relatorio-seguranca-pdf) | Relatório de segurança em PDF + issues GitHub | Gera relatório de auditoria de segurança em PDF (capa, resumo executivo com gráficos, achados detalhados, recomendações) e issues prontas para colar no GitHub, a partir dos achados da auditoria. |
| [`triagem-de-cve`](https://github.com/WallysonDuarte/skill-triagem-de-cve) | Triagem de CVE | Confirma em fonte primária cada CVE citado por print, alerta ou relatório antes de virar correção, e separa confirmado, não confirmado e sem alcance. |
| [`verificacao-cve-servidor-web`](https://github.com/WallysonDuarte/skill-verificacao-cve-servidor-web) | Verificação de CVE em servidor web (visão interna) | Estado de cada CVE confirmado no servidor próprio, lendo o changelog do pacote instalado e a configuração real, com falha de leitura declarada como verificação parcial. |
| [`verificacao-cve-por-banner`](https://github.com/WallysonDuarte/skill-verificacao-cve-por-banner) | Verificação de CVE por banner (visão externa) | Detecção externa de CVE pelo header Server, com tabela versionada, aviso de backport de distro e severidade limitada para evitar falso positivo. |
| [`admin-tema-negocio`](https://github.com/WallysonDuarte/skill-admin-tema-negocio) | Admin com o tema do negócio (cores primária/secundária no cadastro) | Admin multi-tenant sem cor de marca fixa - cores primária e secundária do negócio no portfolio, variáveis CSS sempre com fallback, themeColor() para canvas/Chart.js/Leaflet, applyBrandTheme no TenantService, gravar as duas cores no cadastro de cliente novo. Use em admin frontend multi-tenant, cores, tema, portfolio, gráficos do admin. |
| [`blueprint-da-atividade`](https://github.com/WallysonDuarte/skill-blueprint-da-atividade) | Blueprint da atividade | Documento obrigatório ANTES de executar qualquer atividade (código, correção, análise, laudo, configuração): o que será feito, decisões, arquivos afetados, riscos. Atualizado no fim com resultado, commits, testes e lições. |
| [`casos-de-uso`](https://github.com/WallysonDuarte/skill-casos-de-uso) | Casos de uso da atividade | Escrever no mínimo 5 casos de uso (caminho feliz, limites e erros) antes de executar a atividade, e usá-los como roteiro do teste no sistema. |
| [`catalogo-landingpage`](https://github.com/WallysonDuarte/skill-catalogo-landingpage) | Site público de catálogo (área do cliente + PWA + carrinho + filtros no celular) | Padrão obrigatório de site público de catálogo (05.*.landingpage) que vende ou recebe pedidos pelo AutoVendedor - área do cliente com JWT/OTP, PWA, carrinho com cart-session, filtros no celular, constantes por site, contrato public-chat do backend e as 7 regras aprendidas (Astro :global, dropdown no viewport, ?v= de cache, focusout, CSP estrita, Playwright no celular, permissão de commit em cliente externo). Use em site de catálogo, AutoVendedor, área do cliente, PWA, carrinho, landing page de loja. |
| [`checklist-da-atividade`](https://github.com/WallysonDuarte/skill-checklist-da-atividade) | Checklist da atividade | Lista de cada arquivo/componente a criar ou alterar e de cada passo de entrega, escrita antes de executar e marcada item a item ao concluir. |
| [`checklist-de-atividades`](https://github.com/WallysonDuarte/skill-checklist-de-atividades) | Checklist de atividades (todo agente) | Manter o checklist de atividades em andamento e pendentes do agente, separado por projeto, sempre atualizado durante o trabalho. |
| [`construcao-de-servidor-mcp`](https://github.com/WallysonDuarte/skill-construcao-de-servidor-mcp) | Construção de servidor MCP | Constrói servidor MCP (Model Context Protocol) próprio com segurança - quando vale criar, estrutura, transporte stdio ou HTTP só em 127.0.0.1, nunca porta aberta, segredo fora do código, escopo mínimo, ferramentas de leitura primeiro, validação de entrada, testes e documentação. Use em MCP, MCP server, MCP Builder, expor script ou API como ferramenta para Claude Code, Codex ou outro cliente. |
| [`consulta-de-documentacao-oficial`](https://github.com/WallysonDuarte/skill-consulta-de-documentacao-oficial) | Consulta de documentação oficial da versão instalada | Antes de usar a API de uma biblioteca ou framework, confirma a versão instalada no projeto (package.json, csproj, lock) e consulta a documentação oficial dessa versão (site oficial, changelog, guia de migração, tipos instalados), registrando a fonte. Nunca confia na memória do modelo. Sem serviço externo de terceiros. Use antes de codar com Angular, .NET, Playwright, SDKs e qualquer dependência. |
| [`contrato-front-back`](https://github.com/WallysonDuarte/skill-contrato-front-back) | Contrato frontend-backend | Auditoria obrigatória do contrato entre service Angular e controller .NET - nomes de query params, filtro no repositório, paths do ApiService, singular/plural pela [Route], body igual ao DTO, campos reais da entidade, datetime-local e fuso de Brasília, paths de exportação. Use ao criar ou alterar service Angular que chama a API, DTO, controller ou rota. |
| [`deploy-seguro`](https://github.com/WallysonDuarte/skill-deploy-seguro) | Deploy seguro | Deploy em servidor sem destruir nada - script remoto seguro (aspas simples, set -eu, validação de variável), backup verificado, destino conferido no NGINX, limpeza com find -delete que preserva appsettings/.env/vault/logs, fluxos .NET e Angular, auditoria pós-deploy e higiene de publish/tar/secrets. Use em deploy, publicar, subir para o servidor, scp, tar, ssh, find -delete, rsync, NGINX root. |
| [`economia-de-tokens`](https://github.com/WallysonDuarte/skill-economia-de-tokens) | Economia de tokens e comunicação mínima | Economia de tokens e comunicação mínima - modelo por complexidade (Haiku, Sonnet, Fable), identificar o modelo na primeira linha, leitura cirúrgica com Grep/Glob antes e Read com offset/limit, exemplos OK e RUIM, modo caveman durante a execução. Use ao ler arquivo grande, escolher modelo de subagente, ou sempre que a resposta puder ficar mais curta. |
| [`memoria-e-historico`](https://github.com/WallysonDuarte/skill-memoria-e-historico) | Memory e history | Como ler, aplicar e atualizar o memory do projeto, o history e o memory do agente - leitura completa no início, o que vai no memory e o que vai no history, salvar na hora, credencial só por referência, modelo do bloco de history, checklist de aprendizado, limite de 300 linhas. Use no início e no fim de toda atividade, ao salvar memory, ao registrar history e ao achar segredo no memory. |
| [`migracao-canario`](https://github.com/WallysonDuarte/skill-migracao-canario) | Migração com canário | Regra do canário para migração de dados e mudança de comportamento - aplicar em 1 registro de baixo risco, esperar, validar e só então em massa, com backup antes, worker parado e ordinais reais de enum. Use em updateMany, $set em massa, migração, reprocessar registros, mudar enum ou tipo persistido, reset em massa de senha/token, rotação de chave, limpeza de dados de QA. |
| [`nginx-vhost-seguro`](https://github.com/WallysonDuarte/skill-nginx-vhost-seguro) | Vhost NGINX seguro | Vhost NGINX novo ou subdomínio novo com segurança desde o primeiro deploy - CSP com connect-src para a API, Cloudflare Insights, symlink de sites-enabled, 7 headers obrigatórios, hash sha256 em vez de unsafe-inline, vhost de API com proxy_hide_header, diff com o vhost de referência, redirect 80 por regex, Swagger só em desenvolvimento, conferência com curl -sI. Use em vhost novo, subdomínio, white-label, CSP, headers de segurança. |
| [`padrao-de-projeto`](https://github.com/WallysonDuarte/skill-padrao-de-projeto) | Padrão de projeto (pastas e repositórios) | Padrão de pastas e repositórios de projeto - nomes NN.<projeto>.<componente>, o que vai em cada pasta, organização da 00.documentation, proibições na raiz, raiz sem git, .claude/, mídia acima de 50 MB fora do git, referências antes de renomear, registro no index.html do SoftwareHub e onde ficam testes, evidências e checklists. Use ao criar projeto, criar repositório, mover ou renomear pasta, organizar arquivos fora do lugar. |
| [`padrao-frontend`](https://github.com/WallysonDuarte/skill-padrao-frontend) | Padrão de frontend | Padrões obrigatórios de frontend Angular - favicon e index.html, modais, StorageService criptografado, padrão de login, medidor de senha, máscaras, maxlength, CSS consistente, auth.guard com expiração real, interceptor de 401, fileReplacements, toast por layout, zoneless (NG0908), segurança do admin e testes E2E Playwright por tela. Use em tela nova, formulário, login, modal, guard, interceptor, angular.json, admin frontend. |
| [`penteste-online-gratis`](https://github.com/WallysonDuarte/skill-penteste-online-gratis) | Penteste online gratuito e autorizado | Planejar e executar verificações externas autorizadas, gratuitas e não destrutivas contra sites, com descoberta de ativos, HTTP, portas permitidas e evidência reproduzível. Não executa exploração, credential stuffing, exfiltração ou bypass. |
| [`regra-entrega-obrigatoria`](https://github.com/WallysonDuarte/skill-regra-entrega-obrigatoria) | Regra obrigatória de entrega | Regra obrigatória de entrega de toda atividade: documentar antes (blueprint, casos de uso e checklist), testar no sistema com build de produção, revisar com subagente antes do PR e relatar com evidência. |
| [`relatorio-completo`](https://github.com/WallysonDuarte/skill-relatorio-completo) | Relatório Completo de Domínio (HTML + PDF) | Gera o relatório completo de segurança de um domínio ou subdomínio em HTML exportável para PDF, consolidando os pontos levantados pelas demais skills. |
| [`revisao-pre-pr`](https://github.com/WallysonDuarte/skill-revisao-pre-pr) | Revisão pré-PR por lentes | Revisão obrigatória antes de commit final, PR ou entrega, feita por subagente com contexto novo, usando lentes escolhidas pelo risco do diff. Somente leitura. |
| [`seguranca-login`](https://github.com/WallysonDuarte/skill-seguranca-login) | Segurança de cadastro e login (regra 0000) | Regra 0000 de segurança de cadastro e login - validação de CPF/CNPJ/telefone/e-mail, unicidade, ativação dupla por e-mail e WhatsApp, CAPTCHA após 3 falhas, bloqueio de 30 min após 5, mensagem neutra, tabelas login_attempts e activation_tokens. Use em cadastro, login, ativação de conta, CAPTCHA, recuperação de senha, rate limit de autenticação. |
| [`seguranca-servidor`](https://github.com/WallysonDuarte/skill-seguranca-servidor) | Segurança de servidor, segredos e git | Segurança de servidor, firewall, segredos e git - nunca abrir porta, iptables sem derrubar Docker, whitelist, Cloudflare, Mongo local, arquivos sensíveis no servidor, pasta de secrets, arquivos proibidos no git e .gitignore modelo, auditoria de segurança de projeto novo, WAHA, watcher/terminais e guarda do ffmpeg. Use em firewall, iptables, UFW, porta, SSH, IP, Cloudflare, .gitignore, commit de config, auditoria de segurança, matar processo, WAHA. |
| [`tarefas-utf8`](https://github.com/WallysonDuarte/skill-tarefas-utf8) | Tarefas via HTTP: UTF-8 de ponta a ponta (regra -499999) | Criar ou atualizar tarefa por HTTP preservando UTF-8 de ponta a ponta - serialização explícita, transporte seguro (curl --data-binary @arquivo), proibição de curl -d com acento, subprocess com encoding, servidor rejeitando UTF-8 inválido com 400, leitura de volta e os 4 casos de validação. Use ao criar ou atualizar tarefa via HTTP, mexer no watcher, no endpoint de tarefas ou em prompt que manda criar tarefa. |
| [`teste-no-sistema`](https://github.com/WallysonDuarte/skill-teste-no-sistema) | Teste no sistema | Prova obrigatória de que o desenvolvimento funciona de verdade antes de dizer que terminou - build de produção 0 erros, testes automatizados, uso real da tela/endpoint com evidência e regressão. |

Cada skill fica no próprio repositório `skill-<skill>` (arquivo markdown autocontido `SKILL.md`):
este repositório só traz a definição do agente e a lista das skills que ele usa.

> **Acesso às skills:** os repositórios `skill-*` são privados. Os comandos de clone abaixo só funcionam para quem tem acesso; a definição do agente (`AGENT.md`) é pública.

---

## Instalação rápida

```bash
git clone https://github.com/WallysonDuarte/agente-seguranca-cipher.git
cd agente-seguranca-cipher

# Skills: cada uma vem do próprio repositório skill-<skill>
mkdir -p skills
git clone https://github.com/WallysonDuarte/skill-auditoria-de-aplicacao.git skills/auditoria-de-aplicacao
git clone https://github.com/WallysonDuarte/skill-endurecimento-de-infraestrutura.git skills/endurecimento-de-infraestrutura
git clone https://github.com/WallysonDuarte/skill-gestao-de-segredos.git skills/gestao-de-segredos
git clone https://github.com/WallysonDuarte/skill-autenticacao-e-sessao.git skills/autenticacao-e-sessao
git clone https://github.com/WallysonDuarte/skill-resposta-a-incidente.git skills/resposta-a-incidente
git clone https://github.com/WallysonDuarte/skill-auditoria-codigo-seguranca.git skills/auditoria-codigo-seguranca
git clone https://github.com/WallysonDuarte/skill-auditoria-de-dependencias.git skills/auditoria-de-dependencias
git clone https://github.com/WallysonDuarte/skill-relatorio-seguranca-pdf.git skills/relatorio-seguranca-pdf
git clone https://github.com/WallysonDuarte/skill-triagem-de-cve.git skills/triagem-de-cve
git clone https://github.com/WallysonDuarte/skill-verificacao-cve-servidor-web.git skills/verificacao-cve-servidor-web
git clone https://github.com/WallysonDuarte/skill-verificacao-cve-por-banner.git skills/verificacao-cve-por-banner
git clone https://github.com/WallysonDuarte/skill-admin-tema-negocio.git skills/admin-tema-negocio
git clone https://github.com/WallysonDuarte/skill-blueprint-da-atividade.git skills/blueprint-da-atividade
git clone https://github.com/WallysonDuarte/skill-casos-de-uso.git skills/casos-de-uso
git clone https://github.com/WallysonDuarte/skill-catalogo-landingpage.git skills/catalogo-landingpage
git clone https://github.com/WallysonDuarte/skill-checklist-da-atividade.git skills/checklist-da-atividade
git clone https://github.com/WallysonDuarte/skill-checklist-de-atividades.git skills/checklist-de-atividades
git clone https://github.com/WallysonDuarte/skill-construcao-de-servidor-mcp.git skills/construcao-de-servidor-mcp
git clone https://github.com/WallysonDuarte/skill-consulta-de-documentacao-oficial.git skills/consulta-de-documentacao-oficial
git clone https://github.com/WallysonDuarte/skill-contrato-front-back.git skills/contrato-front-back
git clone https://github.com/WallysonDuarte/skill-deploy-seguro.git skills/deploy-seguro
git clone https://github.com/WallysonDuarte/skill-economia-de-tokens.git skills/economia-de-tokens
git clone https://github.com/WallysonDuarte/skill-memoria-e-historico.git skills/memoria-e-historico
git clone https://github.com/WallysonDuarte/skill-migracao-canario.git skills/migracao-canario
git clone https://github.com/WallysonDuarte/skill-nginx-vhost-seguro.git skills/nginx-vhost-seguro
git clone https://github.com/WallysonDuarte/skill-padrao-de-projeto.git skills/padrao-de-projeto
git clone https://github.com/WallysonDuarte/skill-padrao-frontend.git skills/padrao-frontend
git clone https://github.com/WallysonDuarte/skill-penteste-online-gratis.git skills/penteste-online-gratis
git clone https://github.com/WallysonDuarte/skill-regra-entrega-obrigatoria.git skills/regra-entrega-obrigatoria
git clone https://github.com/WallysonDuarte/skill-relatorio-completo.git skills/relatorio-completo
git clone https://github.com/WallysonDuarte/skill-revisao-pre-pr.git skills/revisao-pre-pr
git clone https://github.com/WallysonDuarte/skill-seguranca-login.git skills/seguranca-login
git clone https://github.com/WallysonDuarte/skill-seguranca-servidor.git skills/seguranca-servidor
git clone https://github.com/WallysonDuarte/skill-tarefas-utf8.git skills/tarefas-utf8
git clone https://github.com/WallysonDuarte/skill-teste-no-sistema.git skills/teste-no-sistema

# Claude Code — skills nativas
cp -r skills/* ~/.claude/skills/

# Qualquer outra CLI — arquivo único de instrução
cat AGENT.md skills/*/SKILL.md > AGENTS.md
```

| CLI | Instalação (Windows / PowerShell) | Onde colocar as skills | Rodar |
|---|---|---|---|
| **Claude Code** | `irm https://claude.ai/install.ps1 \| iex` | `~/.claude/skills/` | `claude -p "<pedido>"` |
| **Codex** | `irm https://chatgpt.com/codex/install.ps1 \| iex` | `AGENTS.md na raiz do projeto` | `codex exec --skip-git-repo-check "<pedido>"` |
| **Grok** | `irm https://x.ai/cli/install.ps1 \| iex` | `passado no prompt` | `grok -p "<pedido>"` |
| **Antigravity** | `irm https://antigravity.google/cli/install.ps1 \| iex` | `passado no prompt` | `agy -p "<pedido>"` |
| **Hermes** | `iex (irm https://hermes-agent.nousresearch.com/install.ps1)` | `passado no prompt` | `hermes` |
| **OpenClaw** | `& ([scriptblock]::Create((iwr -useb https://openclaw.ai/install.ps1))) -NoOnboard` | `~/.openclaw/skills/` | `openclaw agent --local -m "<pedido>"` |
| **OpenCode** | `irm https://opencode.ai/install \| iex` | `AGENTS.md na raiz do projeto` | `opencode` |
| **Kimi Code** | `irm https://code.kimi.com/kimi-code/install.ps1 \| iex` | `passado no prompt` | `kimi -p "<pedido>"` |

Passo a passo por CLI, incluindo macOS/Linux: **[install/README.md](install/README.md)**

---

## Estrutura

```
agente-seguranca-cipher/
├── AGENT.md                 definição canônica do agente
├── .agent/agent.json        metadados legíveis por máquina
├── install/README.md        instalação nas 8 CLIs
└── assets/portrait.png
```

---

## Ecossistema

Este agente faz parte de um time de 9 agentes especializados:

[![Master](https://img.shields.io/badge/Master-00ff41?style=flat-square)](https://github.com/WallysonDuarte/agente-desenvolvedor-master) [![Nova](https://img.shields.io/badge/Nova-9b59b6?style=flat-square)](https://github.com/WallysonDuarte/agente-produto-nova) [![Atlas](https://img.shields.io/badge/Atlas-1abc9c?style=flat-square)](https://github.com/WallysonDuarte/agente-testador-atlas) [![Pixel](https://img.shields.io/badge/Pixel-e91e63?style=flat-square)](https://github.com/WallysonDuarte/agente-designer-pixel) [![Forge](https://img.shields.io/badge/Forge-e67e22?style=flat-square)](https://github.com/WallysonDuarte/agente-arquiteto-forge) [![Cipher](https://img.shields.io/badge/Cipher-c0392b?style=flat-square)](https://github.com/WallysonDuarte/agente-seguranca-cipher) [![Luna](https://img.shields.io/badge/Luna-f39c12?style=flat-square)](https://github.com/WallysonDuarte/agente-marketing-luna) [![Lira](https://img.shields.io/badge/Lira-f0932b?style=flat-square)](https://github.com/WallysonDuarte/agente-redator-lira) [![Rank](https://img.shields.io/badge/Rank-2980b9?style=flat-square)](https://github.com/WallysonDuarte/agente-seo-rank)

[![Hub](https://img.shields.io/badge/ver%20o%20time%20completo-c0392b?style=for-the-badge)](https://github.com/WallysonDuarte/softwarehub-agentes)

---

<div align="center">

## Apoie este trabalho

Os 9 agentes são mantidos de forma independente e publicados abertamente.
Se este material te poupou tempo, você pode retribuir com um café:

<a href="https://buy.stripe.com/bJefZi3wJ4JH18WeuEgA800">
<img src="https://img.shields.io/badge/Apoie--me-R$%2010-c0392b?style=for-the-badge&logo=stripe&logoColor=white" alt="Apoie-me com R$ 10" />
</a>

## Links

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dududev/)
[![Do Zero ao Junior](https://img.shields.io/badge/Do%20Zero%20ao%20Junior-1abc9c?style=for-the-badge)](https://dozeroaojunior.com.br/)
[![Curitiba Software](https://img.shields.io/badge/Curitiba%20Software-2980b9?style=for-the-badge)](https://curitibasoftware.com.br/)
[![SoftwareHub](https://img.shields.io/badge/SoftwareHub-00ff41?style=for-the-badge)](https://softwarehub.com.br/)


</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=c0392b&height=100&section=footer" width="100%" />

# Instalar o agente Cipher

Este agente é um conjunto de arquivos markdown: uma definição (`AGENT.md`) e as skills que ele
referencia, cada uma no próprio repositório `skill-<skill>` (`SKILL.md`). Funciona em qualquer CLI
de agente; o que muda é onde os arquivos são colocados.

## 1. Clonar

```bash
git clone https://github.com/WallysonDuarte/agente-seguranca-cipher.git
cd agente-seguranca-cipher

# skills referenciadas pelo agente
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
```

## 2. Instalar a CLI e carregar o agente

### Claude Code

```powershell
# Windows
irm https://claude.ai/install.ps1 | iex
```

```bash
# macOS / Linux
curl -fsSL https://claude.ai/install.sh | bash
```

- **Definição do agente:** `~/.claude/CLAUDE.md (ou .claude/agents/<nome>.md no projeto)`
- **Skills:** `~/.claude/skills/`
- **Executar:** `claude -p "<pedido>"`
- Lê `skills/<slug>/SKILL.md` nativamente e ativa a skill pela `description`.

### Codex

```powershell
# Windows
irm https://chatgpt.com/codex/install.ps1 | iex
```

```bash
# macOS / Linux
npm i -g @openai/codex
```

- **Definição do agente:** `AGENTS.md (concatene AGENT.md + as skills que for usar)`
- **Skills:** `AGENTS.md na raiz do projeto`
- **Executar:** `codex exec --skip-git-repo-check "<pedido>"`
- Não tem carregamento automático de skills: cole o conteúdo em `AGENTS.md`.

### Grok

```powershell
# Windows
irm https://x.ai/cli/install.ps1 | iex
```

```bash
# macOS / Linux
ver instruções oficiais da CLI
```

- **Definição do agente:** `AGENT.md via prompt inicial`
- **Skills:** `passado no prompt`
- **Executar:** `grok -p "<pedido>"`
- Use o modo one-shot com o AGENT.md no início do prompt.

### Antigravity

```powershell
# Windows
irm https://antigravity.google/cli/install.ps1 | iex
```

```bash
# macOS / Linux
ver instruções oficiais da CLI
```

- **Definição do agente:** `AGENT.md via prompt inicial`
- **Skills:** `passado no prompt`
- **Executar:** `agy -p "<pedido>"`
- Binário `agy`. Não lê arquivos de instrução automaticamente.

### Hermes

```powershell
# Windows
iex (irm https://hermes-agent.nousresearch.com/install.ps1)
```

```bash
# macOS / Linux
ver instruções oficiais da CLI
```

- **Definição do agente:** `AGENT.md via prompt inicial`
- **Skills:** `passado no prompt`
- **Executar:** `hermes`
- Requer API key de um provider (ex.: OpenRouter) antes do primeiro uso.

### OpenClaw

```powershell
# Windows
& ([scriptblock]::Create((iwr -useb https://openclaw.ai/install.ps1))) -NoOnboard
```

```bash
# macOS / Linux
curl -fsSL https://openclaw.ai/install.sh | bash
```

- **Definição do agente:** `AGENT.md como instrução do agente`
- **Skills:** `~/.openclaw/skills/`
- **Executar:** `openclaw agent --local -m "<pedido>"`
- Suporta slash commands e seleção de modelo.

### OpenCode

```powershell
# Windows
irm https://opencode.ai/install | iex
```

```bash
# macOS / Linux
curl -fsSL https://opencode.ai/install | bash
```

- **Definição do agente:** `AGENTS.md`
- **Skills:** `AGENTS.md na raiz do projeto`
- **Executar:** `opencode`
- Lê `AGENTS.md` do projeto; cole o AGENT.md ali.

### Kimi Code

```powershell
# Windows
irm https://code.kimi.com/kimi-code/install.ps1 | iex
```

```bash
# macOS / Linux
ver instruções oficiais da CLI
```

- **Definição do agente:** `AGENT.md via prompt inicial`
- **Skills:** `passado no prompt`
- **Executar:** `kimi -p "<pedido>"`
- Modo one-shot com `-p`.

## 3. Receita rápida (qualquer CLI sem suporte nativo a skills)

```bash
# Monta um único arquivo de instrução com o agente + todas as skills
cat AGENT.md skills/*/SKILL.md > AGENTS.md
```

Depois aponte a CLI para `AGENTS.md` (ou cole o conteúdo como instrução de sistema).

## 4. Usar apenas uma skill

Cada `SKILL.md` é autocontido: pode ser usado isolado, sem o resto do repositório.

```bash
cat skills/auditoria-de-aplicacao/SKILL.md
```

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

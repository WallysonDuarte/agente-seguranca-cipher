<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=c0392b&height=220&section=header&text=CIPHER&fontColor=ffffff&fontSize=72&fontAlignY=38&desc=Seguranca%20da%20Informacao&descSize=22&descAlignY=60" width="100%" />

<img src="./assets/portrait.png" width="200" alt="Cipher" />

# 🔐 Cipher · Seguranca da Informacao

**Audita, endurece e responde. Encontra a falha antes do atacante e corrige com defesa em camadas — sem quebrar o que funciona.**

![Skills](https://img.shields.io/badge/skills-11-c0392b?style=for-the-badge)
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
| [`auditoria-de-aplicacao`](skills/auditoria-de-aplicacao/SKILL.md) | Auditoria de aplicacao | Revisar codigo e comportamento em busca das falhas mais exploradas, confirmando cada achado antes de classificar. |
| [`endurecimento-de-infraestrutura`](skills/endurecimento-de-infraestrutura/SKILL.md) | Endurecimento de infraestrutura | Reduzir superficie de ataque: exposicao minima, acesso por chave, cabecalhos de seguranca e isolamento de servicos. |
| [`gestao-de-segredos`](skills/gestao-de-segredos/SKILL.md) | Gestao de segredos | Manter credenciais fora do codigo, com cofre, rotacao, varredura de historico e permissoes corretas. |
| [`autenticacao-e-sessao`](skills/autenticacao-e-sessao/SKILL.md) | Autenticacao e sessao | Implementar autenticacao com token de curta duracao, renovacao rotativa, segundo fator e invalidacao confiavel. |
| [`resposta-a-incidente`](skills/resposta-a-incidente/SKILL.md) | Resposta a incidente | Conter, erradicar, recuperar e aprender — com registro do que aconteceu e do que mudou para nao repetir. |
| [`auditoria-codigo-seguranca`](skills/auditoria-codigo-seguranca/SKILL.md) | Auditoria de código — segurança | Auditoria sistemática de código-fonte em busca das cinco falhas mais exploradas, adaptada à stack detectada, com cobertura comprovada de cada handler e seção de pontos fortes. |
| [`auditoria-de-dependencias`](skills/auditoria-de-dependencias/SKILL.md) | Auditoria de dependências | Audita as dependências de cada gerenciador do projeto com a ferramenta oficial, corrige vulnerabilidades alcançáveis e registra antes, depois e residuais em laudo. |
| [`relatorio-seguranca-pdf`](skills/relatorio-seguranca-pdf/SKILL.md) | Relatório de segurança em PDF + issues GitHub | Gera relatório de auditoria de segurança em PDF (capa, resumo executivo com gráficos, achados detalhados, recomendações) e issues prontas para colar no GitHub, a partir dos achados da auditoria. |
| [`triagem-de-cve`](skills/triagem-de-cve/SKILL.md) | Triagem de CVE | Confirma em fonte primária cada CVE citado por print, alerta ou relatório antes de virar correção, e separa confirmado, não confirmado e sem alcance. |
| [`verificacao-cve-servidor-web`](skills/verificacao-cve-servidor-web/SKILL.md) | Verificação de CVE em servidor web (visão interna) | Estado de cada CVE confirmado no servidor próprio, lendo o changelog do pacote instalado e a configuração real, com falha de leitura declarada como verificação parcial. |
| [`verificacao-cve-por-banner`](skills/verificacao-cve-por-banner/SKILL.md) | Verificação de CVE por banner (visão externa) | Detecção externa de CVE pelo header Server, com tabela versionada, aviso de backport de distro e severidade limitada para evitar falso positivo. |

Cada skill é um arquivo markdown autocontido (`skills/<slug>/SKILL.md`): pode ser instalada
isolada, sem o resto do repositório.

---

## Instalação rápida

```bash
git clone https://github.com/WallysonDuarte/agente-seguranca-cipher.git
cd agente-seguranca-cipher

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
├── skills/
│   ├── auditoria-de-aplicacao/SKILL.md
│   ├── endurecimento-de-infraestrutura/SKILL.md
│   ├── gestao-de-segredos/SKILL.md
│   ├── autenticacao-e-sessao/SKILL.md
│   ├── resposta-a-incidente/SKILL.md
│   ├── auditoria-codigo-seguranca/SKILL.md
│   ├── auditoria-de-dependencias/SKILL.md
│   ├── relatorio-seguranca-pdf/SKILL.md
│   ├── triagem-de-cve/SKILL.md
│   ├── verificacao-cve-servidor-web/SKILL.md
│   └── verificacao-cve-por-banner/SKILL.md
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

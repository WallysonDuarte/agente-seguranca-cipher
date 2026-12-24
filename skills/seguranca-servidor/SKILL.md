---
name: seguranca-servidor
description: Segurança de servidor, firewall, segredos e git - nunca abrir porta, iptables sem derrubar Docker, whitelist, Cloudflare, Mongo local, arquivos sensíveis no servidor, pasta de secrets, arquivos proibidos no git e .gitignore modelo, auditoria de segurança de projeto novo, WAHA, watcher/terminais e guarda do ffmpeg. Use em firewall, iptables, UFW, porta, SSH, IP, Cloudflare, .gitignore, commit de config, auditoria de segurança, matar processo, WAHA.
---

# Segurança de servidor, segredos e git

## Quando usar

Antes de mexer em firewall, porta, SSH, NGINX, sshd, serviço do servidor, `.gitignore`, arquivo de configuração com segredo, WAHA ou processo local (watcher, terminais, ffmpeg), e ao iniciar projeto novo (auditoria).

## 1. Servidor (regra 0001)

**Nenhuma mudança no servidor sem aprovação explícita. Um IP a mais = vetor de ataque.**

### Nunca sem autorização
1. **Abrir porta no firewall.** "Precisamos" não justifica: explique risco, serviço e prazo. Nada de regra ACCEPT nova (iptables/ipset/UFW), `-p` novo no Docker, serviço em `0.0.0.0` ou liberação no painel Hostinger sem autorização explícita do usuário na conversa atual. Se a tarefa parecer exigir porta aberta: PARE e pergunte; a resposta padrão é o proxy NGINX/Cloudflare existente.
2. **Adicionar IP em whitelist ou `authorized_keys`.** IPs acumulados = vetor (344 ACCEPT → invasão em 13/04/2026). Se for essencial: 2FA por WhatsApp do ServerManager.
3. **Usar `iptables-restore` em produção.** Substitui as chains e derruba o Docker. Use sempre `iptables -A`/`-D` individuais.
4. **Adicionar DROP sem conferir loopback/Docker.**
   - Confira `ACCEPT -i lo` no topo do INPUT; se faltar: `iptables -I INPUT 1 -i lo -j ACCEPT`.
   - Para portas internas (27017 etc.): `iptables -A INPUT -s 172.16.0.0/12 -p tcp --dport PORTA -j ACCEPT` (Docker) + `iptables -A INPUT -s 127.0.0.1 -p tcp --dport PORTA -j ACCEPT` (loopback) ANTES do DROP.
5. **Trocar porta sem atualizar o iptables na mesma operação:**
   - `iptables -A INPUT -p tcp --dport PORTA_NOVA -j DROP` (sempre `-A`, nunca `-I`)
   - `iptables -D INPUT -p tcp --dport PORTA_ANTIGA -j DROP`
   - `iptables-save | tee /etc/iptables/rules.v4`
   - Atualizar o `proxy_pass` do NGINX, se houver.
6. **Expor serviço em `0.0.0.0`** quando deveria ser local. Sempre `127.0.0.1`. Túnel: `-R 127.0.0.1:PORTA`, nunca `-R 0.0.0.0:PORTA`.
7. **Desligar proteção** (fail2ban, auditd, UFW, Helmet, rate limit, CORS). Investigue e configure; não remova.
8. **Deploy sem backup.** Antes de `rm -rf`: confirme backup recente. Antes de mexer em iptables, nginx ou sshd: backup.
9. **Commitar credencial.** Segredos ficam EXCLUSIVAMENTE na pasta de secrets (seção 4).

### Sempre ao operar
- Confirmar em qual servidor está antes de comando destrutivo.
- Nunca `rm -rf` com variável não validada (skill `deploy-seguro`).
- `sudo` explícito; não entrar como root sem necessidade.
- Depois de mexer no firewall: testar a conectividade ANTES de fechar o SSH.
- Na dúvida entre andar e quebrar produção: pare e pergunte.

### Servidores e referência
- VPS principal: SSH na porta `2222`, chave `id_server_nopass`, usuário `ubuntu`. Servidor LLM local: porta `2222`, chave `id_server_nopass`, usuário próprio. Os IPs e usuários estão em "Valores locais" no CLAUDE.md global da máquina (não ficam em skill).
- SSH: `ssh -i ~/.ssh/id_server_nopass -p 2222 ubuntu@<IP-da-VPS>`.
- CORS: tratado SÓ no backend .NET.
- Deploy .NET: build local → SCP → restart do systemd, preservando o `appsettings.json` (detalhe na skill `deploy-seguro`).

### Rede pública
- Serviço novo escuta em `127.0.0.1` e é exposto EXCLUSIVAMENTE pelo NGINX (443) atrás do Cloudflare.
- Domínio/subdomínio novo: SEMPRE proxied no Cloudflare (nuvem laranja). Subdomínio com no máximo 1 nível (`api-vault.dominio.com.br`, nunca `api.vault.dominio.com.br`): o Universal SSL do Cloudflare não cobre multinível.
- Política: a porta 443 da origem será restrita aos IPs do Cloudflare (ipset) assim que terminar a migração dos clientes dos nomes multinível. Não reabrir.

## 2. MongoDB: connection string nunca usa IP público
- **Sempre** `127.0.0.1:27017` ou `localhost:27017`.
- **Nunca** `<IP-público-da-VPS>:27017` (nem em dev, nem em secrets, nem em appsettings).
- Antes de commit/deploy: `grep -r "<IP-público-da-VPS>" appsettings*.json` tem de voltar vazio.

## 3. Arquivos sensíveis no servidor (incidente 02/07/2026)
`appsettings.json` com credenciais do MongoDB foi achado em `/var/www/<api>/`, resultado de deploys acumulados em pasta errada. Não era acessível por HTTP, mas a senha real estava exposta no disco sem necessidade.

| Arquivo | Pasta certa | Pasta PROIBIDA |
|---|---|---|
| `appsettings.json` | `/opt/<projeto>/` (bind mount ou cópia segura) | `/var/www/`, pastas de build, pastas temporárias |
| `.env` | `/opt/<projeto>/` | qualquer outra |
| `*.key`, `*.pem`, `*.pfx` | `/etc/letsencrypt/` ou pasta específica | `/var/www/`, repositórios |
| `appsettings.Development.json` | NUNCA no servidor de produção | — |
| `appsettings.json.bak` | NUNCA — usar backup por dump do MongoDB | — |

- Permissão de `appsettings*` e `.env`: `640` (auditoria de 21/07/2026 achou 205 `appsettings*.json`/`.env` na VPS fora da permissão 640 e 2,1 GB de `publish/`/`*.tar.gz` órfãos em `/opt`).
- Nunca `publish/` ou `.tar.gz` em `/var/www/`.
- Pós-deploy: `find /var/www -name "appsettings*.json" -o -name ".env" -o -name "*.key" 2>/dev/null` tem de voltar VAZIO; se voltar algo, remover IMEDIATAMENTE.

## 4. Segredos: local canônico
- Valor de senha, token, chave de API e connection string com senha: SOMENTE em `D:/PROJETOS/00.documentos/secrets/<projeto>-credentials.md` ou no Vault. Arquivos de configuração reais (appsettings para o deploy) ficam em `D:/PROJETOS/00.documentos/secrets/<projeto>/`.
- Nunca criar ou editar appsettings com credencial dentro da pasta do código.
- Deploy: `scp secrets/<projeto>/appsettings.json ubuntu@<servidor>:/opt/<projeto>/appsettings.json`.
- Dev local: copiar de `secrets/` TEMPORARIAMENTE, sem commitar.
- A pasta `secrets/` nunca vai para o git. Segredo de produção nunca é versionado; é copiado por SCP no deploy.
- Segredo nunca aparece em log, terminal, commit ou memory; não imprimir `/proc/*/environ`, valores de `.env`/appsettings, configuração do WAHA nem dado de cliente.

## 5. Git: arquivos proibidos e `.gitignore`

**Nunca `git add`:**
- Sensíveis: `appsettings.json`, `appsettings.*.json`, `.env`, `secrets.*`, `*.pfx`, `*.key`, `*.pem`
- Build/dependências: `/bin`, `/obj`, `/publish`, `node_modules`, `dist`, `.tar.gz`/`.tgz` de deploy
- Ferramentas: `.vs`, `.angular`, `.claude`, `.git`
- Logs/temporários: `*.log`, `*.tmp`, `*.user`, `.DS_Store`

Só `*.example.json`/`.env.example` com placeholder podem ser commitados.

Antes do commit: `git status` para ver se algo sensível está no stage. `.gitignore` incompleto se corrige antes de commitar. Repositório sem `.gitignore`: criar com o bloco abaixo ANTES do próximo commit.

**Já commitado:** `git rm --cached` + `.gitignore` + commit de limpeza + `git filter-repo --path-glob "*appsettings*" --invert-paths` + force-push (confirmar com o usuário — destrutivo).

**Bloco unificado (todo repositório: frontend, backend, admin, worker):**
```
node_modules/
dist/
build/
.next/
out/
*.tar.gz
*.tgz
publish/
publish_*/
*-publish/
*-publish*/
.env
.env.*
appsettings.json
appsettings.*.json
!appsettings.example.json
*.log
.DS_Store
```
**Mínimo por tipo:**
- .NET: `**/appsettings.json`, `**/appsettings.*.json`, `**/bin/`, `**/obj/`, `**/publish/`, `*.pfx`, `*.key`, `*.pem`
- Angular: `dist/`, `node_modules/`, `.angular/`, `e2e/.auth-state.json`
- Geral: `.env`, `*.log`, `.vs/`

**Auditoria antes de declarar a entrega limpa:** `git ls-files | grep -iE 'appsettings\.(json|.*\.json)$|\.env$|\.tar\.gz$|/publish/'` — qualquer resultado não excluído acima é violação; corrigir antes do commit.

**`.git` em webroot (incidente 21/07/2026, auditoria do servermanager):** o `.git/config` de um site estava baixável por HTTP (repositório sem `.gitignore`, pasta publicada com `.git`, NGINX sem bloqueio de dotfile) — histórico inteiro exposto. NUNCA publique a pasta `.git` em webroot servido por NGINX/Apache. Se o deploy for `git pull` direto na pasta servida, o NGINX TEM de ter `location ~ /\.git { deny all; }` — confira com `curl -I https://<domínio>/.git/config` (403/404, nunca 200).

## 6. Auditoria de segurança (rodar ao iniciar projeto novo)
1. **Source maps:** Angular com `sourceMap` só em `development`, NUNCA em `production`. NGINX nunca serve `*.map`, `*.pdb` nem configs.
2. **Histórico e rastreamento no git:**
   ```bash
   git log --all --name-only --diff-filter=A --format="" | sort -u | \
     grep -iE "appsettings|\.env$|secret|credential|\.key$|\.pem$|\.pfx$|auth"
   git ls-files | grep -iE "appsettings|\.env|\.key$|\.pem$|\.pfx$|bin/|obj/|publish/"
   ```
   Rastreado → `git rm --cached` + `.gitignore`. No histórico → `git filter-repo` (confirmar antes — destrutivo).
3. **`.gitignore` mínimo** (seção 5).
4. **Segredos de produção:** tudo na pasta de secrets — nunca versionado, copiado por SCP no deploy.
5. **Arquivos expostos no servidor:**
   ```bash
   find /opt/<projeto> -name "*.map" -o -name "appsettings*.json" -o -name ".env" \
     -o -name "*.key" -o -name "*.pem" -o -name "*.pdb" 2>/dev/null
   # HTTP: curl -s -o /dev/null -w "%{http_code}" https://<domínio>/main.js.map -> esperado 404
   ```
6. **E2E:** `e2e/.auth-state.json` NUNCA no git — conferir o `.gitignore`.

## 7. WAHA (regra de usurpação de identidade)
- As portas 3010 e 3030 do WAHA são EXCLUSIVAS do ZapVendedor (agentes do sistema). Nenhum outro projeto pode tocá-las; se aparecerem em outro projeto, REMOVA IMEDIATAMENTE e reporte. Outros projetos usam o `IWhatsAppService` padrão para 2FA/WhatsApp.
- **NUNCA altere** `WAHA_INSTANCE`, `WAHA_URL`, `WAHA_ADMIN_PHONE` ou qualquer variável do WAHA sem autorização explícita.
- Consequências: mensagem saindo pelo número ERRADO = usurpação de identidade; bloqueio permanente do número; violação de LGPD/compliance; dano de reputação irreversível.
- Fluxo: (1) PARE IMEDIATAMENTE se houver dúvida; (2) NUNCA altere o `.env` do WAHA sem permissão explícita do usuário; (3) SEMPRE peça confirmação antes de qualquer mudança; (4) achou problema → reporte e espere instrução.
- Regra de ouro: mexer no WAHA sem autorização = potencial crime de usurpação de identidade.

## 8. Processos locais: watcher, terminais e ffmpeg

### Nunca matar o watcher ou outros terminais sem autorização (regra 0002)
Matar o watcher derruba TODOS os terminais web (inclusive deploys em andamento). Buffer de 200 KB: saída perdida = estado indeterminado.

Proibido sem autorização:
- `taskkill /F /PID <watcher>` ou `taskkill /F /IM python.exe` (mata o pai do PTY);
- `taskkill /F /IM claude.exe` (mata outras sessões do Claude Code);
- reiniciar o watcher com `wscript`/`python` se ele já estiver vivo;
- fechar janelas CMD com Claude Code rodando.

Fluxo obrigatório:
1. `curl http://localhost:9111/terminal` — lista os terminais vivos.
2. Se houver outro terminal (`alive:true`, id diferente do seu): **PARE** e peça autorização ao usuário.
3. Se autorizado: a preferência é o usuário reiniciar manualmente.
4. Se o agente PRECISAR reiniciar: avise cada agente de fora com uma tarefa `status:pending` do tipo `watcher-restart-warning` e espere 30 s antes de matar.

O agente PODE matar: filhos de build do PRÓPRIO projeto criados nesta sessão (`dotnet.exe` seu travado, `ng.exe` do seu `ng build`) e PIDs que esta sessão criou e que não afetam terminais de terceiros. Sempre por PID, nunca por nome (`taskkill /IM`).
Regra de ouro: se o PID não foi criado nesta sessão, PARE. Na dúvida, pergunte.

### Guarda do ffmpeg (1 por vez, teto de 80% de CPU)
- A máquina roda a guarda `D:/PROJETOS/00.documentos/scripts/ffmpeg-limitado/guarda_ffmpeg.py` (pythonw, sobe no logon): todo `ffmpeg*.exe`, de qualquer cópia, entra num job com teto de 80% de CPU e só 1 roda por vez; os outros ficam suspensos em fila. Log: `D:/PROJETOS/00.documentos/logs/guarda-ffmpeg.log`.
- PROIBIDO desligar, matar ou contornar a guarda (renomear o ffmpeg, rodar por outro nome, matar o pythonw dela).
- PROIBIDO paralelizar ffmpeg (ThreadPool, vários `&`, vários lotes ao mesmo tempo): processe em série.
- PROIBIDO deixar lote de vídeo rodando escondido com `nohup`/segundo plano depois do turno sem avisar o CTO/usuário.
- Lote longo de vídeo: registre no checklist de atividades (`atividades.py`) e no history, com o jeito de parar (o PID do lote e `taskkill /PID <pid>`; nunca por nome).

## Critério de pronto
- Nenhuma porta, IP, whitelist ou proteção alterada sem autorização registrada na conversa.
- `git status` sem sensível no stage; `.gitignore` presente; auditoria `git ls-files` limpa.
- Nenhum segredo impresso; sensíveis só em `/opt/<projeto>/` com 640.

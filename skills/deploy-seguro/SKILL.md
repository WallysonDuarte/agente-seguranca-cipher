---
name: deploy-seguro
description: Deploy em servidor sem destruir nada - script remoto seguro (aspas simples, set -eu, validação de variável), backup verificado, destino conferido no NGINX, limpeza com find -delete que preserva appsettings/.env/vault/logs, fluxos .NET e Angular, auditoria pós-deploy e higiene de publish/tar/secrets. Use em deploy, publicar, subir para o servidor, scp, tar, ssh, find -delete, rsync, NGINX root.
---

# Deploy seguro

Regras nascidas de incidentes reais. Nenhuma é opcional. O CLAUDE.md global tem o resumo; aqui estão o motivo, os comandos completos e os exemplos.

## Quando usar

Antes de qualquer deploy, backup, limpeza de pasta, `scp`, `tar -x`, `rsync`, `find -delete`, `rm`, `cp` ou `mv` em servidor, e antes de escrever qualquer script que rode por `ssh`, `scp` ou `docker exec`.

## Incidentes que geraram as regras

| Data | O que aconteceu | Regra |
|---|---|---|
| 19/11/2026 | Comando SSH montado em string PowerShell de **aspas duplas** com `\$T`: o PowerShell expandiu `$T` como vazio e o servidor rodou `sudo cp -a /. /var/www/<site>/`, copiando o disco raiz (inclusive `/proc`) para um webroot público; 160 GB lotados em 1 hora. | Script remoto só em aspas simples / here-string literal; `set -eu`; validar variável. |
| 10/09/2026 | Script de deploy gravado com `Out-File -Encoding utf8` (BOM) deixou `$TARGET` vazio; `find $TARGET -mindepth 1 -delete` virou `find -mindepth 1 -delete` e apagou tudo do diretório atual, inclusive `/home/ubuntu/.ssh/authorized_keys`. O SSH ficou trancado; só o console web do provedor recuperou. | Nunca gravar script com `Out-File`/`Set-Content`; `"$TARGET"` entre aspas e validado. |
| 18/09/2026 e 23/09/2026 | `find -delete` sem `-not -name "*.env"` apagou `stripe.env` e derrubou a API (`Failed to load environment files`). Aconteceu **duas vezes** porque a correção ficou só no memory do projeto. | Sempre preservar `*.env`, `vault*` e todo `EnvironmentFile=`. |
| 30/09/2026 | `cp` de backup falhou por permissão (sem `sudo` em `/opt`), o script seguiu por causa do `;` e apagou o destino sem backup. | Backup com `sudo` e `&&`, verificado; sem backup, ABORTAR. |
| 14/05/2026 | Deploy em pasta errada: código-fonte do backend ficou exposto pelo NGINX; vários sites caíram. | Conferir o destino no NGINX antes; auditoria pós-deploy. |
| 02/07/2026 | Deploys sem limpar o destino acumularam 15+ níveis de `publish/publish/publish/...` em `/var/www/<api>/worker/`, com `appsettings.json` de credenciais reais multiplicado em cada nível. | `publish/` nunca em `/var/www`, nunca aninhado, destino limpo antes de extrair. |
| Sem data (lição do CTO em lote paralelo de correções) | Agentes de projetos diferentes que dividem o mesmo backend publicaram ao mesmo tempo, e um sobrescreveu o outro com build local desatualizado. | Trava de deploy por serviço e publicar só o último commit de origin (seção 11). |
| 16/08/2026 | Auditoria achou 13+ pastas `publish` aninhadas, `appsettings.json` com segredo real em `/var/www`, arquivos de staging esquecidos em `/tmp` e backups com segredo acumulando em `/opt`. | Higiene de publish, `/tmp` e `*.bak-*`. |

## Regras

### 1. Script remoto (anti-incidente 19/11)
1. Script remoto (ssh, scp, docker exec) montado no PowerShell vai SEMPRE em **aspas simples** `'...'` ou **here-string literal** `@'...'@`. NUNCA aspas duplas com `$VAR` ou `\$VAR`. No Git Bash, use `'...'` ou heredoc com delimitador entre aspas (`<<'EOF'`).
2. Todo script remoto começa com `set -eu`.
3. Antes de `cp`, `mv`, `rm`, `rsync`, `tar -x` ou `find -delete`, valide cada variável de caminho no mesmo script:
   `[ -n "$T" ] && [ "$T" != "/" ] && [ -d "$T" ] || { echo ABORT; exit 1; }`
4. Prefira caminho literal em comando destrutivo. NUNCA `cp -a "$X/."`, `rm -rf "$X"/*` ou `--delete` com variável que não foi validada no mesmo script. NUNCA `rm -rf /*` nem `rm -rf /`.
5. Antes de comando destrutivo, confirme em qual servidor está (`hostname`). Use `sudo` explícito; não entre como root sem necessidade.
6. PowerShell 5.1 remove aspas duplas internas de argumentos passados a executáveis nativos: script com `"$T"` não vai inline pelo PowerShell; use o arquivo LF/ASCII (seção 2) ou o Git Bash.

### 2. Arquivo de script e BOM (incidente 10/09)
1. **NUNCA** grave script de deploy com `Out-File` ou `Set-Content` (inserem BOM sem avisar). Use só:
   - `[System.IO.File]::WriteAllText(caminho, conteudo, [System.Text.Encoding]::ASCII)` (texto puro ASCII, com quebras de linha LF);
   - ou comando SSH inline, sem arquivo.
2. Antes de rodar script criado no PowerShell, confira que não há BOM: `xxd deploy.sh | head -1` NÃO pode começar com `efbbbf`.
3. Prefira comando SSH inline a arquivo de script em deploy simples.

### 3. `find -delete` e variáveis (incidentes 10/09, 18/09, 23/09)
1. PROIBIDO `find $VAR -delete` ou `find $VAR -mindepth 1 -delete` com variável que possa estar vazia. Guarda obrigatória:
   `[ -z "$TARGET" ] && { echo "TARGET vazio — abortando"; exit 1; }`
2. Valide `$TARGET` antes de QUALQUER operação destrutiva:
   `TARGET=/opt/meuprojeto` e `[ -d "$TARGET" ] || { echo "ERRO: $TARGET não encontrado — abortando deploy"; exit 1; }`
3. Padrão seguro de limpeza de pasta de deploy (sempre `"$TARGET"` entre aspas, que impede expansão vazia):
   ```bash
   TARGET=/opt/meuprojeto
   [ -d "$TARGET" ] || { echo "ABORT: destino ausente"; exit 1; }
   find "$TARGET" -mindepth 1 \
     -not -name "appsettings.json" \
     -not -name "appsettings*.json" \
     -not -name "*.env" \
     -not -path "$TARGET/vault*" \
     -not -path "$TARGET/logs*" \
     -delete
   ```
   - `-not -name "*.env"` preserva TODOS os `.env` (`stripe.env`, `.env` etc.).
   - `-not -path "$TARGET/vault*"` preserva a pasta `vault/`, o `vault.json` e tudo que começa com "vault".
4. **OBRIGATÓRIO:** antes de QUALQUER `find -delete` em pasta de serviço .NET, rode `sudo systemctl cat <serviço>` e veja as linhas `EnvironmentFile=`. Cada arquivo listado ali tem de ser excluído explicitamente do `find`.

### 4. Espaço em disco e backup (incidente 30/09)
1. Antes de backup ou deploy no servidor, confira o disco de destino (`df -h /` no Linux ou o espaço livre da unidade no Windows). Com menos de 2 GB livres, ABORTE e reporte.
2. Backup remoto antes de qualquer `find -delete` ou extração, com `sudo` e `&&`. Em `/opt` o usuário `ubuntu` não cria pastas:
   `sudo cp -a "$TARGET" "$BK" && [ -d "$BK" ] || { echo ABORT-BACKUP; exit 1; }`
3. NUNCA encadeie backup e limpeza com `;`. Sem backup, ABORTE o deploy.
4. Backup do `appsettings.json` antes de qualquer `rm`. Antes de `rm -rf`, confirme que existe backup recente.

### 5. Destino conferido no NGINX (incidente 14/05)
1. Antes de qualquer deploy, leia a configuração do NGINX e confirme EXATAMENTE qual pasta recebe qual build:
   `grep -E 'server_name|root' /etc/nginx/sites-enabled/<domínio>`. Na dúvida da pasta, `grep root /etc/nginx/sites-enabled/<domínio>`. NUNCA adivinhe.
2. O nome do tar TEM de bater com o projeto. NUNCA use um tar genérico em várias pastas.
3. Frontend ≠ Landing page ≠ Admin ≠ App: cada subprojeto tem a sua pasta no servidor:
   - `*-site` = landing page / site público
   - `*-app` = aplicação Angular (frontend)
   - `*-admin` = painel admin
   - `/opt/*-api` = API backend
   - `/opt/*-worker` = worker / serviço em segundo plano
4. Se a pasta de destino não bate com o tar: **PARE e pergunte** antes do `find -delete`.
5. NUNCA faça deploy do mesmo tar em duas pastas diferentes sem confirmação explícita do usuário.
6. Log obrigatório: antes do `find -delete` em produção, escreva no terminal `DEPLOY: <tar> -> <pasta-destino> (confirmado via NGINX)`.

### 6. Pasta publish, tar e temporários (incidentes 02/07 e 16/08)
1. Build local em `D:/temp/<projeto>/` — NUNCA dentro da pasta do código.
2. PROIBIDO criar `publish/` dentro da pasta do projeto (ex.: `D:/PROJETOS/meuprojeto/publish/`) e PROIBIDO `git add publish/`.
3. PROIBIDO deploy de `publish/` aninhado (ex.: `/opt/meuprojeto/publish/publish/`) e PROIBIDO `scp` de uma pasta `publish/` para dentro de outra `publish/` no servidor:
   ```bash
   # ERRADO — extrai publish/ DENTRO do publish/ existente
   scp -r ./publish/ ubuntu@<servidor>:/var/www/projeto/publish/
   # Resultado: /var/www/projeto/publish/publish/publish/... (sem fim)
   ```
4. Sempre limpe o destino ANTES de extrair (padrão da seção 3); deploy sem limpar o destino cria pastas aninhadas.
5. `publish/` aninhado encontrado no servidor: remova assim que confirmar que o serviço roda sem ele.
6. Depois do deploy, remova o tar e todos os temporários de `/tmp` no servidor; NUNCA deixe arquivo de staging para trás. NUNCA deixe `publish/` ou `.tar.gz` em `/var/www/` ou `/tmp/`.
7. Em `/opt/*` não pode acumular `publish/`, `publish_*/`, `*-publish*/` nem `.tar.gz` de deploys anteriores: apague o publish/tar temporário assim que o app em execução estiver saudável.
8. Backups: apague `*.bak-*` antigos de `/opt` depois de confirmar que o deploy novo está estável; nunca acumule.

### 7. Segredos no deploy
1. NUNCA faça deploy de `appsettings.json` com segredo real no tar ou no git: use Vault ou variáveis de ambiente. O appsettings real só vai de `D:/PROJETOS/00.documentos/secrets/<projeto>/` direto para `/opt/<projeto>/` por `scp`.
2. NUNCA coloque `appsettings*.json` em `/var/www`: configuração de backend fica só em `/opt/<projeto>/`.
3. NUNCA faça deploy de `appsettings.Development.json` em produção.
4. Permissão de arquivo de configuração: `640`, NUNCA `644` nem `666`.
5. Com `Vault:Enabled=true`, o `appsettings.json` NÃO pode ter valor real: só strings vazias.

### 8. Fluxo .NET (backend/worker)
Build local → tar sem appsettings → scp para `/tmp` → backup → limpeza segura → extração em `/opt/<projeto>` → restaurar appsettings de secrets → restart systemd → apagar o tar.
```bash
# 1. Build local fora do repositório (nunca commitar o resultado)
dotnet publish -c Release --no-self-contained -o D:/temp/<projeto>/publish
# 2. Tar EXCLUINDO appsettings (os sensíveis ficam em secrets/)
tar -czf D:/temp/<projeto>/<projeto>-api.tar.gz -C D:/temp/<projeto>/publish . --exclude='appsettings*.json'
# 3. Enviar para /tmp do servidor
scp -i ~/.ssh/id_server_nopass -P 2222 D:/temp/<projeto>/<projeto>-api.tar.gz ubuntu@<servidor>:/tmp/
```
No servidor (Git Bash, heredoc literal — nada é expandido localmente):
```bash
ssh -i ~/.ssh/id_server_nopass -p 2222 ubuntu@<servidor> 'bash -s' <<'EOF'
set -eu
T=/opt/<projeto>
BK=/opt/<projeto>.bak-$(date +%Y%m%d%H%M)
TAR=/tmp/<projeto>-api.tar.gz
[ -n "$T" ] && [ "$T" != "/" ] && [ -d "$T" ] || { echo ABORT; exit 1; }
[ -f "$TAR" ] || { echo ABORT-TAR; exit 1; }
hostname; df -h /
sudo systemctl cat <serviço> | grep EnvironmentFile= || true
sudo cp -a "$T" "$BK" && [ -d "$BK" ] || { echo ABORT-BACKUP; exit 1; }
echo "DEPLOY: <projeto>-api.tar.gz -> $T (confirmado via NGINX)"
sudo find "$T" -mindepth 1 -not -name 'appsettings*.json' -not -name '*.env' \
  -not -path "$T/vault*" -not -path "$T/logs*" -delete
sudo tar -xzf "$TAR" -C "$T"
rm "$TAR"
sudo systemctl restart <serviço>
sudo systemctl is-active <serviço>
EOF
```
Se um `EnvironmentFile=` estiver fora dos padrões preservados, acrescente `-not -name '<arquivo>'` antes de rodar.
Restaurar o appsettings (só quando ele mudou): `scp -P 2222 D:/PROJETOS/00.documentos/secrets/<projeto>/appsettings.json ubuntu@<servidor>:/opt/<projeto>/appsettings.json` e depois `sudo chmod 640`.

Mesmo fluxo pelo PowerShell (here-string literal, gravado em LF/ASCII, conferido e enviado):
```powershell
$script = @'
set -eu
T=/opt/<projeto>
[ -n "$T" ] && [ "$T" != "/" ] && [ -d "$T" ] || { echo ABORT; exit 1; }
sudo systemctl restart <serviço> && sudo systemctl is-active <serviço>
'@
$arq = 'D:/temp/<projeto>/deploy-<projeto>.sh'
[System.IO.File]::WriteAllText($arq, ($script -replace "`r`n", "`n"), [System.Text.Encoding]::ASCII)
# conferir: xxd D:/temp/<projeto>/deploy-<projeto>.sh | head -1  (não pode começar com efbbbf)
scp -P 2222 $arq ubuntu@<servidor>:/tmp/deploy-<projeto>.sh
ssh -p 2222 ubuntu@<servidor> 'bash /tmp/deploy-<projeto>.sh; rm -f /tmp/deploy-<projeto>.sh'
```

### 9. Fluxo Angular / front estático
1. Front estático (Angular/Astro SSG): use `D:/PROJETOS/00.documentos/scripts/deploy-static-safe.sh <dist> <destino> <domínio-nginx>` (confirma o root no NGINX, backup `sudo` verificado, verificação HTTP + hash, rollback automático, poda de backups). Rode antes com `--dry-run`. Não reinvente o deploy à mão.
2. Se for à mão: NUNCA `sudo rm -rf /var/www/app/* && cp -r src/*` (deixa sobras). Use `sudo find /var/www/app -mindepth 1 -delete && sudo tar -xzf build.tar.gz -C /var/www/app/` (com a validação e o backup das seções 1 e 4).
3. Confira: `ls *.js | wc -l` bate com o build local e `find . -name index.html` retorna 1.

### 10. Confirmação de deploy
1. Deploy faz parte da entrega: depois do commit, pergunte "Posso fazer o deploy agora?" (ou execute, se o deploy do projeto for automático). "Fazer depois" é proibido; sem deploy, a tarefa NÃO está concluída (PARCIAL).
2. Deploy em produção sempre mostra o resumo e espera aprovação: projeto, origem, destino e serviço. Vários componentes: liste todos antes de confirmar.
3. Use o script de deploy do projeto quando existir e espere ele terminar.

### 11. Trava de deploy por serviço e último commit de origin (serviço compartilhado)
Vale para todo deploy de backend/worker e é obrigatória quando o serviço é publicado por mais de um projeto ou agente. A trava cobre do build à auditoria: conferir "último commit" sem a trava na mão não impede que outro agente publique no meio e você sobrescreva com build velho.
1. **Pegar a trava ANTES do build** (comando curto, sem `trap`: a trava fica até o passo 5):
   ```bash
   ssh -i ~/.ssh/id_server_nopass -p 2222 ubuntu@<servidor> 'bash -s' <<'EOF'
   set -eu
   SVC=<serviço>
   [ -n "$SVC" ] || { echo ABORT-SVC; exit 1; }
   L=/tmp/deploy-$SVC.lock
   D=$(mktemp)  # dono escrito antes e movido para dentro: a trava nunca fica sem dono
   printf 'dono=%s\nterminal=%s\ninicio=%s\n' "<agente>/<projeto>" "<id do terminal>" "$(date -Is)" > "$D"
   if ! mkdir "$L" 2>/dev/null; then
     rm -f "$D"; echo "TRAVADO: outro deploy de $SVC em andamento:"; cat "$L/dono" 2>/dev/null || true
     exit 1
   fi
   mv "$D" "$L/dono"
   cat /opt/$SVC/.deploy-sha 2>/dev/null || echo SEM-SHA-PUBLICADO
   EOF
   ```
   O `mkdir` é atômico: dois agentes ao mesmo tempo não pegam a mesma trava. Saída `TRAVADO`: pare aqui (passo 6).
2. **Com a trava na mão, publicar só o último commit de origin** (o `find -delete` do deploy preserva `.deploy-sha`: acrescente `-not -name '.deploy-sha'`; `SEM-SHA-PUBLICADO` num serviço que já está no ar = pare e confira com quem publicou por último): `git fetch origin`, pasta limpa (`git status --porcelain` vazio) e `git rev-parse HEAD` igual a `git rev-parse origin/<branch>`; se não for, libere a trava (passo 5) e pare. Se o passo 1 mostrou um SHA publicado, ele tem de estar no seu histórico: `git merge-base --is-ancestor <sha-publicado> HEAD`; se não estiver, alguém publicou algo que você não tem: libere e pare. Prefira compilar numa worktree criada de `origin/<branch>`.
3. **Script de deploy** (fluxo da seção 8): logo depois do `set -eu`, confira que a trava é sua e, depois de extrair o pacote, grave o SHA publicado (depois da extração, porque a limpeza do destino apaga arquivos soltos):
   ```bash
   L=/tmp/deploy-<serviço>.lock
   grep -qxF 'dono=<agente>/<projeto>' "$L/dono" || { echo ABORT-TRAVA-NAO-E-SUA; exit 1; }
   # ... backup, limpeza segura, extração ...
   echo '<sha>' | sudo tee /opt/<serviço>/.deploy-sha >/dev/null
   ```
4. **Depois do deploy de serviço compartilhado:** auditoria pós-deploy do serviço e de **todos** os sites que dependem dele (não só o do seu projeto), com a funcionalidade de cada um. Registre no relatório o SHA publicado.
5. **Liberar a trava** ao terminar, com sucesso ou com erro (inclusive quando parou no passo 2 ou o script falhou), só se for sua:
   `ssh ... 'set -eu; L=/tmp/deploy-<serviço>.lock; grep -qxF "dono=<agente>/<projeto>" "$L/dono" && rm -rf "$L"'`
6. **Trava de outro dono:** não apague e não "force". Leia o `dono`; espere o outro deploy terminar e recomece do passo 1. Só é órfã quando tem mais de 60 min **e** o terminal do dono não está vivo (lista de terminais local), ou quando tem mais de 60 min e está sem arquivo `dono`; nesse caso remova só aquela trava, registre no history quem era o dono e avise o CTO.

## Auditoria pós-deploy (obrigatória depois de cada deploy)

1. **Conteúdo no servidor:** `ls <pasta>` e confirme o tipo esperado:
   | Componente | Conteúdo esperado |
   |---|---|
   | Frontend Angular | `index.html` + `chunk-*.js` + `main-*.js` |
   | Landing page | `index.html` + `assets/` |
   | Backend .NET | `*.dll` + `appsettings.json` |
   | Backend Node.js | `package.json` + `src/` ou `server.js` |
   | Blog Astro SSG | `index.html` + `_astro/` |
   | Worker .NET | `*.Worker.dll` + `appsettings.json` |
2. **Nenhum conteúdo errado:**
   - Código-fonte (`.cs`, `.csproj`, `.sln`, `01-Presentation/`) em pasta de frontend → incidente **CRÍTICO**: PARE, reporte e limpe IMEDIATAMENTE depois do reporte.
   - Chunks JS de outro projeto → ERRADO: limpar e refazer o deploy.
   - Pasta vazia → precisa de novo deploy.
   - Algo que não é do artefato (`opt/`, `proc/`, `etc/`, `home/`...) → PARE imediatamente, não "mova o lixo", não repita o comando e reporte ao CTO/usuário.
3. **Testar a URL:** `curl -s -o /dev/null -w '%{http_code}' https://<domínio>/` — `200` = OK | `403/404` = falta conteúdo | `502/503` = serviço caído. Teste a conexão antes de declarar sucesso; se o SSH falhar depois do deploy, o script quebrou algo no diretório home.
4. **Serviço** (backend/worker): `sudo systemctl is-active <serviço>`.
5. **Funcionalidade:** use a função entregue em produção; HTTP 200 sozinho não prova a entrega.
6. **Limpeza e conferência de sensíveis:**
   ```bash
   rm -rf /tmp/<projeto>*                       # staging
   find /opt/<projeto> -type d -name 'publish*' ! -path '/opt/<projeto>'   # publish aninhado: remover depois de conferir
   find /var/www /tmp -name "publish" -type d 2>/dev/null                  # deve voltar VAZIO
   find /var/www -name "appsettings*.json" -o -name ".env" -o -name "*.key" 2>/dev/null   # deve voltar VAZIO; se voltar algo, remover IMEDIATAMENTE
   ```
7. **Relatório:**
   ```
   | Componente | URL | Pasta no servidor | HTTP | Status |
   |---|---|---|---|---|
   | site | https://dominio.com.br | /var/www/xxx | 200 | OK |
   | app | https://app.dominio.com.br | /var/www/xxx | 200 | OK |
   | api | https://api.dominio.com.br | /opt/xxx | active | OK |
   ```

## Checklist pré-deploy
- [ ] Build em `D:/temp/<projeto>/` (não dentro do código)
- [ ] Nenhum appsettings com valor real no tar
- [ ] Destino bate com o NGINX (`grep -E 'server_name|root' /etc/nginx/sites-enabled/<domínio>`)
- [ ] Tar com o nome do projeto, para uma pasta só
- [ ] Script em aspas simples / here-string / heredoc `<<'EOF'`, com `set -eu`, sem BOM
- [ ] Disco de destino com 2 GB ou mais livres
- [ ] `EnvironmentFile=` conferidos e excluídos do `find`
- [ ] Backup `sudo cp -a ... && [ -d "$BK" ]` verificado
- [ ] Trava `/tmp/deploy-<serviço>.lock` pega ANTES do build, com dono e terminal
- [ ] Com a trava: HEAD = `origin/<branch>`, pasta limpa e SHA publicado anterior no histórico
- [ ] SHA gravado em `/opt/<serviço>/.deploy-sha` e trava liberada no fim (sucesso ou erro)
- [ ] Confirmação do usuário com projeto/origem/destino/serviço

## Critério de pronto
- Auditoria pós-deploy feita (conteúdo, HTTP, `is-active`, funcionalidade) e tabela no relatório.
- `/tmp`, `publish` aninhado e tar removidos; `find` de sensíveis em `/var/www` vazio.
- Deploy registrado no history do projeto; configuração nova de deploy registrada no memory.

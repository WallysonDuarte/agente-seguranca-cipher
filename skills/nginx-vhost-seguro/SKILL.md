---
name: nginx-vhost-seguro
description: Vhost NGINX novo ou subdomínio novo com segurança desde o primeiro deploy - CSP com connect-src para a API, Cloudflare Insights, symlink de sites-enabled, 7 headers obrigatórios, hash sha256 em vez de unsafe-inline, vhost de API com proxy_hide_header, diff com o vhost de referência, redirect 80 por regex, Swagger só em desenvolvimento, conferência com curl -sI. Use em vhost novo, subdomínio, white-label, CSP, headers de segurança.
---

# Vhost NGINX seguro

## Quando usar
Todo vhost novo, todo subdomínio novo acrescentado a um arquivo de vhost multimarca, toda marca white-label clonada e toda mudança de CSP/headers. Sempre proxied no Cloudflare, subdomínio de 1 nível e serviço em `127.0.0.1` (skill `seguranca-servidor`).

## CSP e subdomínios
- `connect-src 'self'` bloqueia chamadas a subdomínios: `app.dominio.com.br` → `api.dominio.com.br` fica **bloqueado**. Correção: `connect-src 'self' https://api.dominio.com.br wss:`.
- Com Cloudflare Analytics: acrescente `https://static.cloudflareinsights.com` em `script-src` e em `connect-src`.
- **Confira o symlink:** `ls -la /etc/nginx/sites-enabled/<domínio>` — pode ser arquivo real (não symlink). Edite o arquivo real, não o de `sites-available`.
- Backup do arquivo do vhost antes de editar; `sudo nginx -t` antes do reload.

## Headers obrigatórios (incidente 26/08/2026)
Auditoria do TrustSiteMonitor (13 relatórios em zapvendedor/zapemployer/zapworker/iavendedor): marcas white-label criadas sobre um domínio já endurecido saíram com `'unsafe-inline'` ainda na CSP, sem `Referrer-Policy`/`Permissions-Policy` e com a condição do redirect HTTP→HTTPS quebrada só no subdomínio novo, porque a condição do domínio base não foi estendida. Causa raiz: headers e redirects endurecidos uma vez no vhost de referência e nunca propagados aos irmãos criados depois.

Todo vhost novo (e todo subdomínio novo num vhost multimarca) TEM de sair, desde o primeiro deploy — nunca "ajustar depois":
1. **Sem `'unsafe-inline'` em `script-src`.** Calcule o hash `sha256-` de cada `<script>` inline (`openssl dgst -sha256 -binary <<< '<texto exato do script>' | openssl base64`) e liste-os explicitamente. Script gerado por requisição/dinâmico: mova para arquivo externo em vez de tentar hash de alvo móvel.
2. **Conjunto obrigatório em todo `location` que serve HTML** (espelhe exatamente; ajuste a lista do `Permissions-Policy` só se o app realmente precisar de câmera/microfone/geo/pagamento):
   ```
   add_header X-Frame-Options "SAMEORIGIN" always;
   add_header X-Content-Type-Options "nosniff" always;
   add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
   add_header Referrer-Policy "strict-origin-when-cross-origin" always;
   add_header Permissions-Policy "camera=(), microphone=(), geolocation=(), payment=()" always;
   add_header X-XSS-Protection "1; mode=block" always;
   add_header Content-Security-Policy "..." always;
   ```
3. **Vhost de API/proxy** acrescenta `Cross-Origin-Opener-Policy`, `Cross-Origin-Resource-Policy` e `proxy_hide_header` de cada um dos headers acima (mais `X-Powered-By`), para o app de upstream não vazar um conjunto mais fraco pelo proxy — referência: o bloco de `api.autovendedor.com.br`.
4. **Ao clonar um vhost para nova marca/subdomínio:** faça o diff do arquivo novo contra o vhost de referência endurecido (ex.: `autovendedor.com.br`) header a header antes do primeiro deploy — não copie só `server_name`/`root` supondo que os headers vêm junto.
5. **Blocos de redirect HTTP (`listen 80`) que tratam `$host` por domínio** (`if ($host = dominio.com.br)`) TÊM de ser atualizados na MESMA mudança sempre que um subdomínio novo entrar — prefira uma única condição por regex (`if ($host ~ ^(dominio\.com\.br|www\.dominio\.com\.br|app\.dominio\.com\.br|admin\.dominio\.com\.br)$)`) a uma lista crescente de `if`, para que um subdomínio esquecido falhe de forma visível em vez de dar 404 silencioso em HTTP.
6. **Swagger/OpenAPI/playground GraphQL só atrás de `IsDevelopment()`** (ou checagem de ambiente equivalente) no próprio framework, sem depender de bloqueio no NGINX — confira que `curl -s https://api.<domínio>/swagger/index.html` volta 404 em produção em todo backend novo antes do primeiro deploy.
7. **Página de Termos de Uso / Política de Privacidade (LGPD) faz parte do núcleo da entrega de toda landing page pública**, não é detalhe para depois — não entregue o projeto sem ela (regra "sem placeholder em fluxo obrigatório").
8. **Depois de endurecer qualquer vhost, confira que os headers chegam ao cliente** (Cloudflare ou outro proxy pode remover/sobrescrever): `curl -sI https://<domínio>/` e confirme cada header na resposta real, não só no arquivo de configuração.

## Checklist
- [ ] CSP sem `'unsafe-inline'` em `script-src`, com hashes e `connect-src` da API
- [ ] 7 headers em todo `location` de HTML; vhost de API com COOP, CORP e `proxy_hide_header` (+ `X-Powered-By`)
- [ ] Diff header a header com o vhost de referência
- [ ] Redirect 80 por regex atualizado na mesma mudança
- [ ] Swagger 404 em produção
- [ ] `curl -sI` mostrando cada header na resposta real

## Critério de pronto
`nginx -t` ok, saída do `curl -sI` com os headers guardada como evidência e Swagger 404.

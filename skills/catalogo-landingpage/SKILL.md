---
name: catalogo-landingpage
description: Padrão obrigatório de site público de catálogo (05.*.landingpage) que vende ou recebe pedidos pelo AutoVendedor - área do cliente com JWT/OTP, PWA, carrinho com cart-session, filtros no celular, constantes por site, contrato public-chat do backend e as 7 regras aprendidas (Astro :global, dropdown no viewport, ?v= de cache, focusout, CSP estrita, Playwright no celular, permissão de commit em cliente externo). Use em site de catálogo, AutoVendedor, área do cliente, PWA, carrinho, landing page de loja.
---

# Site público de catálogo (área do cliente + PWA + carrinho + filtros no celular)

## Quando usar
Todo site público de catálogo/landing (`05.*.landingpage`) que vende ou recebe pedidos pelo AutoVendedor, atual ou futuro. Padrão OBRIGATÓRIO desde 03/10/2026. Nunca reinvente: copie os arquivos da implementação de referência e mude só as constantes por site.

## Implementação de referência (copiar daqui)
O caminho da implementação de referência está em "Valores locais" no CLAUDE.md global da máquina (é pasta de cliente; não fica em skill). Arquivos:
- `public/js/customer-auth.js` — sessão/JWT (30 dias, refresh a cada 60 min), login por OTP, login por telefone+senha, captcha, espelho do bloqueio, `me`, `setPassword`, `cartSession`, `orders(page)`, `orderDetail(id)`, `logout`.
- `public/js/customer-auth-modal.js` — telas de login/OTP/senha/bloqueio/"Meus dados"/"Meus pedidos", menu do usuário (`placeMenu()` limita o dropdown ao viewport), lista de pedidos paginada + modal de detalhe do pedido.
- `src/components/CustomerAuthModal.astro` — markup + CSS (`<style is:global>` para nós criados por JS: o CSS com escopo do Astro NÃO alcança nós dinâmicos).
- Cabeçalho: `#cauth-btn` (Entrar) + `#cauth-user`/`#cauth-user-btn`/`#cauth-menu` (Meus dados / Meus pedidos / Sair) + `#pwa-install-btn`.
- PWA: `public/manifest.webmanifest`, `public/sw.js`, `public/js/pwa-install.js`, rodapé `#pwa-install-banner`, modal iOS `#pwa-ios-modal`.
- Carrinho: cliente logado NUNCA recebe outro código de WhatsApp; o carrinho chama `CustomerAuth.cartSession()` (`POST customer/cart-session`) para obter uma sessão de carrinho verificada; a quantidade é um input digitável (1–9999, `maxlength=4`, cresce com os dígitos via `--len`), enviada no blur/Enter; Esc restaura.
- Filtros do catálogo: no celular (≤ 992 px) o bloco de busca/filtros é um `<details id="filtersAccordion">` com o título **Filtros avançados**, fechado por padrão, com selo de filtros ativos; no desktop fica aberto e não recolhe.

## Constantes por site (mudar ao portar)
`CHAT_KEY` (chave de chat do site no AutoVendedor), prefixo de `STORAGE_KEY`/`LOCK_KEY`/chave de DISMISS, prefixo de eventos (`<site>:customer-login|ready|refreshed|logout|login-locked`), cores do tema, ícones (PNG de PWA 192/512 gerados do logo do cliente sobre o fundo da marca), nome/cores do manifest, query `?v=` em todo asset JS/CSS.
Site **sem preço público**: `data-show-prices="false"` no `#cauth-modal` — os pedidos mostram só itens/quantidades, nunca valores.

## Contrato do backend (genérico, multi-tenant, já em produção nos `PublicChatController*`)
`POST /api/public-chat/session|otp/send|otp/verify|otp/resend`, `customer/issue-jwt|refresh|logout|me|password|login-password|captcha|cart-session`, `GET customer/orders?page=` (10 por página, mais novos primeiro, rascunhos excluídos: `status=pending` sem `orderNumber`), `GET customer/orders/{id}` (só pedidos do próprio cliente → 404 nos outros). Política de login: 3 falhas → captcha, 5 → bloqueio de 30 min (o servidor manda; o front espelha). Quantidade de item no carrinho 1–9999 (`PutCartItem`). `total`/`price` de pedidos antigos podem estar gravados como STRING — converta de forma tolerante (`Num()`).
Admin: `/clientes` tem "Resetar senha" e "Desbloquear"; "Fonte" mostra chat/whatsapp/telegram/site. O NGINX tem de fazer proxy de `/api/public-chat/` na mesma origem para `127.0.0.1:5081` com o `Origin` do site.

## Regras aprendidas (não repetir os bugs)
1. `<style>` do Astro tem escopo → use `:global()` / `<style is:global>` para tudo que é criado por JS (`innerHTML`, `createElement`).
2. Dropdown/menu com `position:absolute; right:0` estoura quando o gatilho fica à esquerda no celular → meça e limite ao viewport; teste em 360/390/768/1366.
3. O navegador guarda JS em cache por 4 h → sempre troque o `?v=` ao mudar um script; HTML novo + JS velho quebra a tela.
4. `input.value = x` dentro de um handler de `input` faz o navegador pular o `change` → use `focusout` e só reatribua quando o valor mudou.
5. **Site com CSP estrita** (`script-src` com hashes sha256, `script-src-attr 'none'`): SEM `onclick` inline e SEM scripts `is:inline`; ponha o código em `/js/*.js` externo. Hashes inline na CSP quebram se um script inlinado pelo Astro mudar — depois do build, calcule o hash dos blocos `<script>` inline do `dist/index.html` e compare com a CSP antes do deploy.
6. Teste o celular com viewports do Playwright (a extensão do Chrome não consegue redimensionar uma janela maximizada); teste os fluxos reais no Chrome logado do usuário; apague dados de QA por um marcador explícito (nunca `deleteMany({})`).
7. Blueprint (skill `blueprint-da-atividade`) + memory + history em cada porte; projeto de cliente externo: NÃO faça commit/push sem permissão explícita.

## Critério de pronto
Fluxo completo testado (login OTP, carrinho com cliente logado, pedido, "Meus pedidos") nos 4 viewports, hashes da CSP conferidos com o `dist/index.html` e `?v=` trocado.

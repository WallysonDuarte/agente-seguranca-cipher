---
name: admin-tema-negocio
description: Admin multi-tenant sem cor de marca fixa - cores primária e secundária do negócio no portfolio, variáveis CSS sempre com fallback, themeColor() para canvas/Chart.js/Leaflet, applyBrandTheme no TenantService, gravar as duas cores no cadastro de cliente novo. Use em admin frontend multi-tenant, cores, tema, portfolio, gráficos do admin.
---

# Admin com o tema do negócio (cores primária/secundária no cadastro)

## Quando usar
Ao criar ou alterar tela, CSS ou gráfico de um admin compartilhado entre negócios (`03.*.admin.frontend`) e ao cadastrar cliente novo. Obrigatório desde 04/10/2026.

## Regras
Cada negócio (`portfolios`) guarda `primaryColor` e `secondaryColor` (`#RRGGBB`; vazio = padrão azul/dourado). O admin (bundle compartilhado por todos os tenants) NÃO pode ter cor de marca fixa:
1. Estilos usam `var(--primary,#1a4fa0)`, `var(--primary-strong,#12305e)`, `var(--primary-light,#2a5fb8)`, `var(--primary-soft,#e8f0fb)`, `var(--brand,#0d2c5c)` (menu lateral), `var(--accent,#d9a441)`, `var(--accent-strong,#b8842f)` — sempre com fallback. Nunca hex fixo desses valores em CSS novo.
2. Canvas/Chart.js/Leaflet (não resolvem `var()`): `themeColor('--primary'|'--accent', fallback)` de `core/brand-theme.ts`.
3. O tema é aplicado pelo `TenantService` (`applyBrandTheme`) a partir de `GET portfolio`; as cores derivadas saem por `color-mix`. Cores novas entram no cadastro: a equipe em `admin.autovendedor.com.br/portfolios` ou o próprio negócio em Detalhes da empresa → Identidade visual.
4. Todo projeto novo / cliente novo: gravar as duas cores do cliente no `portfolio` junto com o cadastro (sem elas o admin fica azul/dourado).

## Critério de pronto
`grep` sem hex fixo de marca no CSS novo; tela conferida com dois tenants de cores diferentes.

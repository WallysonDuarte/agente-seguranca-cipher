---
name: contrato-front-back
description: Auditoria obrigatória do contrato entre service Angular e controller .NET - nomes de query params, filtro no repositório, paths do ApiService, singular/plural pela [Route], body igual ao DTO, campos reais da entidade, datetime-local e fuso de Brasília, paths de exportação. Use ao criar ou alterar service Angular que chama a API, DTO, controller ou rota.
---

# Contrato frontend-backend

## Quando usar
Sempre que um service do frontend chamar a API, ou um controller, DTO ou rota mudar. Na revisão pré-PR, a lente `revisao-pre-pr/lentes/contrato.md` cobre o mesmo tema.

## Os 8 itens
1. **Query params com nomes idênticos.** O frontend envia `busca`? O controller tem `[FromQuery] string? busca`. Não `search`, não `term`. Parâmetro sobrando é ignorado em silêncio, sem erro visível.
   **Auditoria:** `grep -rn "params\.\|\.set\(" src/app/core/services/` × `grep -rn "\[FromQuery\]" Controllers/`.
2. **`GetAllAsync` não filtra campo específico.** Repositório sem override devolve **tudo**, ignorando `search`/`busca`. Implemente `GetPagedFilteredAsync(clienteId, int page, size, <filtros>)` na interface — **nunca sobrecarregue** o `GetPagedAsync` do `IGenericRepository<T>`.
3. **Paths do ApiService sem barra inicial nem `/api/`.** OK: `api.get('user/profile')`. ERRADO: `api.get('/user/profile')` ou `api.get('/api/user/profile')`.
   **Auditoria:** `grep -rn "api\.get\('/\|api\.post\('/\|api\.put\('/\|api\.delete\('" src/`.
4. **Singular × plural: leia a `[Route]` do controller.** A fonte única da verdade é o atributo `[Route]` do backend.
   **Auditoria:** `grep -rn "api\.get\|api\.post\|api\.put" src/app/core/services/ | grep -E "'[a-z]+(s|es)/"`.
5. **Body de POST/PUT com campos idênticos ao DTO.** O ASP.NET ignora campo a mais, mas não injeta o que falta; `[Required]` faltando → 400 sem mensagem clara. **Leia o DTO do backend** antes de mapear no service.
6. **Campos reais antes de mapear.** Nunca suponha `IsActive` — pode ser `IsBanned`, `IsDeleted`, `Status`, `Enabled` etc. Leia a entidade antes de escrever o map.
7. **Datas `datetime-local` vêm sem fuso** (`"2026-04-24T14:30"`): o backend **não supõe UTC**. Correto no controller: `TimeZoneInfo.ConvertTimeToUtc(DateTime.Parse(str), brasiliaZone)`. Exibição no frontend: `Intl.DateTimeFormat` com `timeZone: 'America/Sao_Paulo'`.
8. **Paths de exportação espelham as rotas do controller.** Ex.: controller com `[HttpGet("consultas/pdf")]` → o frontend usa `exportacao/consultas/pdf`. Nunca crie path genérico divergente do backend.

## Critério de pronto
As 3 auditorias por grep rodadas sem divergência e cada chamada alterada testada com curl ou Playwright contra o backend real.

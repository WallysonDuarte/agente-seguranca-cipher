---
name: padrao-frontend
description: Padrões obrigatórios de frontend Angular - favicon e index.html, modais, StorageService criptografado, padrão de login, medidor de senha, máscaras, maxlength, CSS consistente, auth.guard com expiração real, interceptor de 401, fileReplacements, toast por layout, zoneless (NG0908), segurança do admin e testes E2E Playwright por tela. Use em tela nova, formulário, login, modal, guard, interceptor, angular.json, admin frontend.
---

# Padrão de frontend

## Quando usar
Toda tela, formulário, componente de login, modal, guard/interceptor ou configuração de build Angular, inclusive em admin (`03.*.admin.frontend`).

## Favicon e index.html (obrigatório)
- **Nunca entregue com o favicon padrão do framework.**
- Crie `public/favicon.svg` (identidade visual + iniciais/ícone) e `public/favicon.ico` (fallback).
- O `index.html` referencia os dois: `<link rel="icon" type="image/svg+xml" href="favicon.svg">` + `<link rel="alternate icon" type="image/x-icon" href="favicon.ico">`.
- Checklist: `lang="pt-BR"` | `<title>` com o nome real | `<meta name="description">` | `<meta name="theme-color">` com a cor primária | fonte pelo Google Fonts, se houver.
- **Auditoria:** `grep -E "favicon.svg|favicon.ico" src/index.html && grep "lang=pt-BR" src/index.html && grep "<title>" src/index.html`.

## Modais (comportamento fixo)
- **Fecham SÓ pelo botão X ou Cancelar — NUNCA clicando fora (backdrop).**
- `.modal-backdrop` sem `(click)="closeModal()"`. `.modal-panel` não precisa de `(click)="$event.stopPropagation()"`.
- Popovers e menus flutuantes podem fechar clicando fora.

## localStorage criptografado
- **Nunca texto puro** — use o `StorageService` com XOR+base64 (sem dependências).
- API: `set(key,value,persistent?)`, `get<T>(key)`, `setString`, `getString`, `remove`.
- `persistent=true` → localStorage; `false` → sessionStorage (limpa ao fechar).
- Filtros, ordenação e preferências: localStorage criptografado.

## Login (padrão obrigatório)
- **"Lembrar-me"** marcado por padrão no primeiro acesso; preferência salva.
- Com lembrar-me: token no localStorage. Sem: sessionStorage + `autocomplete="off"` nos campos.
- **Rate limit:** 3 falhas → CAPTCHA matemático; 5 falhas → bloqueio de 30 min com contagem regressiva (regras completas na skill `seguranca-login`).
- **Mostrar/ocultar senha** em todo campo de senha (ícone de olho).

## Senhas fortes
- Medidor em tempo real na criação e na troca.
- Critérios: 8+ caracteres, maiúscula, minúscula, número, especial (6 critérios).
- Visual: barra colorida (Muito fraca → vermelho | Fraca → laranja | Razoável → amarelo | Boa → verde-claro | Forte → verde).
- `PasswordStrengthComponent` com signal `input()`.

## Máscaras e validação
| Campo | Máscara | maxlength | Validação |
|---|---|---|---|
| CPF | `000.000.000-00` | 14 | dígitos verificadores |
| CNPJ | `00.000.000/0000-00` | 18 | dígitos verificadores |
| Fixo | `(00) 0000-0000` | 14 | — |
| Celular | `(00) 00000-0000` | 15 | 9º dígito |
| E-mail | — | 254 | formato + domínio |
| CEP | `00000-000` | 9 | + ViaCEP automático |

Máscaras pelo handler `(input)` — sem dependência externa.

## CSS consistente nos campos
Ao mudar formulário: confira visualmente e no CSS (`border`, `border-radius`, `padding`, `font-family`, `font-size`, `color`, `background`). Senha com mostrar/ocultar: só o `padding-right` aumenta para o ícone; o resto é idêntico. Checkboxes: mesma fonte e cor dos labels.

## Limites de entrada
- **Nenhum `<input>` ou `<textarea>` sem `maxlength`.**
- Padrão: nome 100 | e-mail 254 | telefone 15 | senha 128 | título 200 | descrição 500 | observações 2000.
- O backend valida com `[MaxLength]` ou equivalente.

## Guard, interceptor e token expirado
- Todo projeto tem `auth.guard` e `jwt.interceptor`.
- **O guard valida a expiração REAL** (decodifica o JWT, `exp * 1000 > Date.now()`) — nunca só a presença do token.
- **Sem lembrar-me + expirado:** redireciona para o login.
- **Com lembrar-me + expirado:** refresh automático (reautenticação silenciosa) → redireciona só se o refresh falhar.
- **Interceptor:** põe o token nas chamadas autenticadas; 401 em qualquer endpoint protegido → logout + redirecionar para o login (não só na checagem de auth).
- Nunca deixe o usuário preso com token inválido vendo zeros ou erros silenciosos.
- Referência: `admin-auth.service.ts` + `error.interceptor.ts` do projeto CuritibaSoftware (2026-04-04 em diante).

### Interceptor de 401 exclui TODAS as rotas `/auth/`
```typescript
if (error.status === 401 && !req.url.includes('/auth/')) {
  // refresh token
}
```
Errado: excluir só `/auth/refresh-token` — o login também gera 401 em credencial inválida e o erro é consumido em silêncio. Correto: excluir **todas as rotas `/auth/`**.

## Angular: `fileReplacements` em production (obrigatório)
```json
// angular.json -- "production"
"fileReplacements": [{
  "replace": "src/environments/environment.ts",
  "with": "src/environments/environment.prod.ts"
}]
```
Sem isso = bug silencioso: o build de produção usa o `environment.ts` (dev) → URLs de localhost. **Auditoria:** `grep -A5 '"production"' angular.json | grep -c "fileReplacements"` tem de voltar >= 1.

## Angular: container de toast por layout
O toast não é herdado entre layouts standalone. **Cada layout** (`auth-layout`, `main-layout`, `admin-layout`) tem o próprio container, com inscrição no `ToastService` em `OnInit/OnDestroy` + `Subscription` explícita.

## Angular: zoneless × zone.js (NG0908)
Projeto com `--experimental-zoneless` ou sem `zone.js` usa **exclusivamente** `provideZonelessChangeDetection()`. Usar `provideZoneChangeDetection` sem zone.js → **NG0908**: o app renderiza `<app-root></app-root>` vazio, sem erro visível.
```typescript
export const appConfig: ApplicationConfig = {
  providers: [
    provideZonelessChangeDetection() // correto para zoneless
  ]
};
```
**Conferir:** `ls node_modules/zone.js 2>/dev/null && echo "PRESENTE" || echo "AUSENTE"`.

## Admin frontend: segurança (`03.*.admin.frontend`)
- **Token no sessionStorage** (não localStorage) — expira ao fechar a aba.
- **Sem checkbox "lembrar-me"** no login do admin.
- **Rate limit no sessionStorage** (não localStorage) — zera ao fechar a aba: 3 falhas → CAPTCHA; 5 → bloqueio de 30 min.
- `.gitignore` antes do PRIMEIRO commit: `node_modules/`, `dist/`, `.angular/`, `*.env`.
- **JWT com a claim `isAdmin: "true"`** (além de `role`) — o controller verifica antes de processar.
- Rota separada: `[Route("api/admin")]` + `[Authorize]`.
- Cores do admin multi-tenant: skill `admin-tema-negocio`.

## Testes (obrigatórios para toda tela/evento/correção)
- Tela nova: E2E (Playwright) cobrindo renderização, campos, eventos, validações e fluxos críticos.
- Funcionalidade nova: criar/atualizar os testes na **mesma sessão**.
- Correção de bug: teste que reproduz o bug e verifica a correção.
- Comportamento mudou: atualize os testes existentes — não deixe quebrados.
- Rode antes de concluir (use `playwright.prod.config.ts` se existir) e informe PASS/FAIL.
- Sem estrutura de teste: crie antes de qualquer funcionalidade. Os testes E2E ficam em `06.<p>.teste/e2e/`.
- **Não existe "fazemos depois" — teste não escrito = funcionalidade incompleta.** Execução e evidência: skill `teste-no-sistema`.

## Critério de pronto
Auditorias de favicon, `fileReplacements` e `maxlength` rodadas; E2E da tela passando; prints de evidência citados no blueprint.

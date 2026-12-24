---
name: seguranca-login
description: Regra 0000 de segurança de cadastro e login - validação de CPF/CNPJ/telefone/e-mail, unicidade, ativação dupla por e-mail e WhatsApp, CAPTCHA após 3 falhas, bloqueio de 30 min após 5, mensagem neutra, tabelas login_attempts e activation_tokens. Use em cadastro, login, ativação de conta, CAPTCHA, recuperação de senha, rate limit de autenticação.
---

# Segurança de cadastro e login (regra 0000)

## Quando usar
Ao criar ou alterar cadastro, login, ativação de conta, reenvio de código ou proteção contra força bruta, no frontend ou no backend.

## Cadastro
1. **Validação:** CPF/CNPJ (dígitos verificadores), telefone (sequência válida), e-mail (domínio válido).
2. **Unicidade:** e-mail OU WhatsApp já usado → bloquear com mensagem específica.
3. **Ativação dupla obrigatória:** e-mail (link válido por 24 h) + WhatsApp (código de 6 dígitos, válido por 10 min). Acesso só depois das duas confirmações.

## Login
- 3 tentativas com falha → CAPTCHA matemático.
- 5 tentativas com falha → bloqueio de 30 min com contagem regressiva.
- Contagem por IP + e-mail.
- Depois do bloqueio: `"Conta bloqueada temporariamente"` (não revelar se o e-mail existe).

## Backend
- Tabela `login_attempts` (ip, email, timestamp, blocked_until).
- Tabela `activation_tokens` (userId, tokenEmail, tokenWhatsApp, expiresAt, confirmations).
- Reenvio com cooldown (ex.: 1 min).
- O servidor é a autoridade do bloqueio; o front só espelha.

## Frontend
Padrão de tela de login (lembrar-me, sessionStorage, mostrar/ocultar senha, medidor de força) na skill `padrao-frontend`. WhatsApp de ativação usa o `IWhatsAppService` padrão (nunca as portas 3010/3030 do WAHA, exclusivas do ZapVendedor).

## Critério de pronto
Casos de uso cobrindo: cadastro válido, documento inválido, e-mail/WhatsApp repetido, ativação só por e-mail (sem acesso), 3 falhas (CAPTCHA), 5 falhas (bloqueio 30 min e mensagem neutra).

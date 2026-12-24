---
name: migracao-canario
description: Regra do canário para migração de dados e mudança de comportamento - aplicar em 1 registro de baixo risco, esperar, validar e só então em massa, com backup antes, worker parado e ordinais reais de enum. Use em updateMany, $set em massa, migração, reprocessar registros, mudar enum ou tipo persistido, reset em massa de senha/token, rotação de chave, limpeza de dados de QA.
---

# Migração com canário

**Toda migração de dados ou mudança que afete o comportamento do sistema começa com UM documento/registro, espera, valida — só então aplica em todos.**

## Quando usar (obrigatório)
- Migração de campo no MongoDB (`updateMany`, `$set` em massa).
- Mudança de enum ou de tipo de campo já persistido.
- Script que reprocessa registros existentes.
- Mudança em campo lido por IA, worker ou cron (`stage`, `status`, flags, permissões).
- Reset de senha em massa, invalidação de token, rotação de chave.
- Operação com filtro amplo (`{$or}`, `{}`, sem `_id` específico).

## Procedimento
1. **Backup obrigatório ANTES de qualquer update:**
   - Mongo: coleção `<coll>_bkp_<desc>_<AAAAMMDD>` com `insertMany` dos documentos originais.
   - Arquivo: `cp <arquivo> <arquivo>.bkp-<timestamp>`.
2. **Pausar dependências:** se a migração toca campo lido por worker/cron, `systemctl stop <svc>` ANTES, aplicar, validar e só então `start`.
3. **Enums/tipos:** antes de migrar, extrair a DLL do backup e descompilar com `ilspycmd <dll> -o /tmp/decomp` para ver os ordinais reais. Nunca supor que a ordem antiga do enum é igual à atual.
4. **Escolher 1 registro de baixo risco:** `isDemo:true` > conta de dev > registro antigo. Nunca o crítico.
5. **Aplicar só nele** com `updateOne`.
6. **Esperar 1-5 min** (o ciclo do worker mais lento).
7. **Validar** logs, estado, endpoints e UI.
8. **Se quebrou** → reverter o canário e diagnosticar.
9. **Se passou** → `updateMany`.

## Dados de QA
Dado de teste/QA é apagado por um marcador explícito (ex.: campo `qaMarker` ou prefixo no nome), NUNCA com `deleteMany({})`.

## Regra de ouro
**"Posso seguir?" é barato. Dado corrompido em massa é caro. Em operação destrutiva com suposição não verificada, peça confirmação explícita.**

## Checklist
- [ ] Backup `<coll>_bkp_<desc>_<AAAAMMDD>` (ou `.bkp-<timestamp>`) feito e contado
- [ ] Worker/cron parado quando lê o campo
- [ ] Ordinais de enum conferidos com `ilspycmd`
- [ ] Canário (`updateOne`) aplicado em registro de baixo risco e validado após 1-5 min
- [ ] Só então `updateMany`; worker religado

## Critério de pronto
Canário validado, massa aplicada, backup guardado e a operação registrada no history do projeto.

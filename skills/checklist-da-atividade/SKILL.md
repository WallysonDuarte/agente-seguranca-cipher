---
name: checklist-da-atividade
description: Lista de cada arquivo/componente a criar ou alterar e de cada passo de entrega, escrita antes de executar e marcada item a item ao concluir.
---

# Checklist da atividade

## Quando usar

Em toda atividade, dentro do blueprint (skill `blueprint-da-atividade`), antes de executar. Não confundir com o checklist de atividades por agente (`checklist-de-atividades`, que registra o andamento no script `atividades.py`); os dois são obrigatórios.

## Procedimento

1. Antes de executar, listar como caixas de marcação:
   - **cada arquivo/componente** a criar, alterar ou remover (caminho exato);
   - **cada passo de entrega**, sempre presentes:

```
- [ ] Blueprint com casos de uso escrito antes de executar
- [ ] <arquivo 1> ...
- [ ] <arquivo N> ...
- [ ] Teste automatizado criado/atualizado para o que mudou
- [ ] Build de produção com 0 erros na branch
- [ ] Build do merge simulado com o destino (quando houver PR)
- [ ] Testes automatizados existentes rodados (resultado)
- [ ] Teste no sistema cobrindo os casos de uso, com evidência
- [ ] Regressão das telas/rotas vizinhas
- [ ] Pré-PR com subagente; ALTA e MÉDIA confirmados corrigidos
- [ ] Commit e push; hash local = remoto
- [ ] Deploy pedido ("Posso fazer o deploy agora?") e feito; funcionalidade validada em produção (sem deploy = PARCIAL)
- [ ] Memory e history do projeto atualizados
```

2. No topo do checklist, registrar: `## [DATA] -- [ATIVIDADE]`, Status, Início/Fim, Arquivos alterados e Descrição. O checklist fica dentro do blueprint em `00.<p>.documentation/backlog/` (a antiga pasta `atividades/checklist/<atividade>/` está aposentada).
3. Marcar `[x]` **só com evidência** do item (comando rodado, arquivo, print). Item que não se aplica: `[-] <item> — não se aplica: <motivo>`.
4. Item que ficou pendente: deixar `[ ]` com o motivo e declarar a entrega como **PARCIAL**.

## Critério de pronto

- Nenhum `[ ]` sem motivo na entrega; tudo marcado tem evidência no "Resultado" do blueprint.

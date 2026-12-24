---
name: checklist-de-atividades
description: Manter o checklist de atividades em andamento e pendentes do agente, separado por projeto, sempre atualizado durante o trabalho.
---

# Checklist de atividades (todo agente)

## Quando usar

Em toda sessão de trabalho, do começo ao fim. O checklist é como o CTO e o usuário sabem o que
cada agente tem aberto em cada projeto, inclusive depois de um terminal morrer ou o orquestrador
reiniciar.

## Onde fica

- Um checklist por agente, dividido por projeto, com as seções **Em andamento**, **Bloqueadas**,
  **Pendentes** e **Concluídas (7 dias)**.
- O caminho e o script (`atividades.py`) estão nas regras globais da máquina. Use **só o
  script**; nunca edite o JSON nem o `.md` gerado à mão.
- Use o seu próprio id de agente (o nome da sua pasta de agente) e o nome do projeto igual ao
  do terminal (ex.: `meusite.com.br`).

## Procedimento

1. **Início da sessão:** `listar <agente> --projeto <projeto>`. Se houver atividade em andamento
   sua nesse projeto, retome por ela antes de começar outra coisa. **Ao retomar, a passagem é
   contexto, não prova:** antes de editar, confira `git status`, `git log` e `git ls-remote` (o
   commit citado existe e está no remoto?), os arquivos citados e o último build/teste; confira cada
   recurso listado (o PID ainda vive? a trava é de quem? a worktree existe?). O que não bater com a
   passagem é tratado como não feito.
2. **Pedido novo:** `add <agente> <projeto> "<título curto>" --status andamento --criterio "<fato
   que prova que terminou>" --terminal <id do terminal, se souber>`. Guarde o ID devolvido.
   Pedido que fica para depois: `--status pendente`.
3. **Durante o trabalho:** a cada passo relevante (arquivo gerado, commit, teste, publicação),
   `fato <agente> <ID> "<o que foi verificado>"`. Em lote longo, a cada 10 itens.
4. **Esperando decisão do usuário ou algo externo:** `bloquear <agente> <ID> --motivo "<o que
   falta e de quem>"`.
5. **Fim:** `concluir <agente> <ID> --evidencia "<commit, teste, URL com HTTP, contagem de
   arquivos>"`. Sem evidência verificável não se conclui; deixe em andamento.
6. **Desistiu ou foi substituída:** `cancelar <agente> <ID> --motivo "<por quê>"`.
7. **Ao parar no meio (fim do turno, antes de restart, troca de agente, terminal para fechar):**
   registre a passagem: `passagem <agente> <ID> --feito "<o que foi feito, com a evidência>"
   --restante "<o que falta>" --impedimento "<o que está travado e por quem, se houver>"
   --recursos "pid:1234;porta:5080;worktree:<caminho>;trava:<caminho>"`. Tipos de recurso: `pid`,
   `porta`, `worktree`, `trava`, `banco`, `servico`, `arquivo`, `branch`, `outro`. `--recursos`
   substitui a lista; `--recursos ""` limpa.
8. **Recurso liberado** (processo encerrado, worktree removida, trava apagada, banco de teste
   apagado): `liberar <agente> <ID> <tipo:valor>` (ou `todos`). O `concluir`/`cancelar` avisa se
   ainda sobrou recurso registrado.
9. **Antes de encerrar o turno:** confira que nada está "em andamento" sem trabalho de fato
   acontecendo. Se parou, registre o último fato, o motivo e a passagem.

## Regras

- Texto em PT-BR com acentos. Texto longo ou vindo de outra CLI: grave em arquivo UTF-8 e passe
  `@caminho` no argumento.
- Nunca coloque segredo, senha, token, dado pessoal de cliente nem IP interno no checklist
  (vale também para `--feito`, `--restante` e `--recursos`).
- Só registre como recurso o que esta atividade criou. A regra global de processos continua valendo:
  quem retoma não encerra PID que não criou na própria sessão; recurso órfão é apontado ao CTO ou ao
  usuário, que decide.
- O checklist não substitui o history do projeto: os dois são atualizados.
- Uma atividade por entrega verificável. Não abra duplicata: o `add` devolve o ID existente se a
  mesma atividade já estiver aberta no projeto.

## Critério de pronto

- Toda atividade em que você trabalhou nesta sessão está no checklist com o estado real.
- Nenhuma atividade "em andamento" sem fato recente; concluídas têm evidência.
- Atividade parada no meio tem passagem; nenhuma concluída ou cancelada fica com recurso registrado.

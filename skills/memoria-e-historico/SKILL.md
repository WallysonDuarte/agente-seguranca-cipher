---
name: memoria-e-historico
description: Como ler, aplicar e atualizar o memory do projeto, o history e o memory do agente - leitura completa no início, o que vai no memory e o que vai no history, salvar na hora, credencial só por referência, modelo do bloco de history, checklist de aprendizado, limite de 300 linhas. Use no início e no fim de toda atividade, ao salvar memory, ao registrar history e ao achar segredo no memory.
---

# Memory e history

## Quando usar
No início de toda sessão (ler), sempre que algo for criado ou mudado (salvar na hora) e no fim de toda atividade (history + checklist de aprendizado).

## Onde fica
- Memory do projeto (diretório único): `D:/PROJETOS/00.documentos/memory/<projeto>.memory`.
- History do projeto: `D:/PROJETOS/00.documentos/memory/history/<projeto>.history`.
- Memory do agente: `D:/PROJETOS/00.AGENTES/<agente>/memory.md`; skills do agente: `D:/PROJETOS/00.AGENTES/<agente>/skills.md`.
- Regras globais: CLAUDE.md global. Segredos: `D:/PROJETOS/00.documentos/secrets/<projeto>-credentials.md` (ou Vault).
- Regra de projeto nunca vai em `CLAUDE.md` de projeto (proibido criar ou editar; se existir, apague depois de confirmar que o conteúdo está no `.memory`). Motivo: CLAUDE.md de projeto duplica as regras globais e infla o contexto em 60-135 KB por projeto.

## Ler (regra zero)
1. A PRIMEIRA ferramenta da sessão é `Read` no `.memory` do projeto. Sem exceção.
2. Identifique o projeto pela pasta de trabalho.
3. Liste `D:/PROJETOS/00.documentos/memory/` e leia **TODOS** os arquivos com o nome do projeto (os sufixos variam: `-backend`, `-frontend`, `-api`).
4. Leia tudo POR COMPLETO (exceção à leitura cirúrgica) antes de qualquer código, grep, build ou comando.
5. Não existe memory: PARE e pergunte se deve ser criado. Nada até a resposta.
6. Agente especializado: leia também `D:/PROJETOS/00.AGENTES/<agente>/memory.md`.

## Aplicar, não só ler
1. Extraia as regras ativas (padrões, restrições, proibições).
2. Aplique na tarefa atual — toda decisão respeita o memory.
3. O memory diz que algo existe → use; não reinvente. Antes de negar, tente mais variantes de busca: o memory prevalece.
4. O memory diz para NÃO fazer algo → não faça.
**Ler sem aplicar = não ter lido.**

## Salvar na hora (o contexto pode compactar a qualquer instante)
**Credencial nunca vai no memory:** o VALOR de senha, token, API key, chave de acesso e connection string com senha vai SOMENTE no arquivo de secrets (ou no Vault). O memory registra só o que não é sensível (host, porta, banco, bucket, e-mail/usuário) e aponta para o arquivo de secrets. Nunca imprima valor de segredo ao ler memory/secrets (mascare ou mostre só arquivo:linha).
**Achou segredo no memory:** copie para o arquivo de secrets, confira que chegou e só então mascare no memory.

Obrigatório salvar no memory:
- toda credencial: só ONDE ela está (arquivo de secrets / código do Vault), host, usuário — nunca o valor;
- todo usuário de demonstração/teste (e-mail, userId, perfil, finalidade) — a senha vai no secrets;
- todo endpoint novo (rota, método, descrição);
- todo worker novo (nome, intervalo, finalidade);
- toda correção de bug crítico (o que estava errado, o que foi corrigido, causa raiz);
- toda configuração de deploy (portas, caminhos, serviços, comandos específicos);
- todo arquivo criado em lote (pasta, quantidade, finalidade).

## O que vai no memory (orienta a próxima sessão)
OK:
- credenciais só como referência (caminho do secrets ou código do Vault, host, porta, usuário);
- usuários de demonstração/teste (e-mail, userId, perfil) — senha no secrets;
- padrões de arquitetura do projeto (estrutura de pastas, convenções, decisões técnicas fixas);
- regras de negócio que afetam a implementação ("campo X sempre UTC", "enum Y serializado como string");
- bugs críticos corrigidos com a causa raiz (para não repetir);
- endpoints e workers existentes (rota, método, finalidade);
- configurações de deploy (portas, caminhos, serviços, comandos);
- restrições e proibições do projeto ("nunca usar IP público", "WAHA só na porta 3000").

NÃO vai no memory (vai no history):
- lista de commits;
- arquivos mudados em cada sessão;
- "o que foi feito hoje/nesta sessão";
- funcionalidades implementadas com data;
- histórico de deploys feitos;
- qualquer coisa com data que descreve o passado em vez de orientar o futuro.

Limite: **300 linhas**. Acima disso há histórico dentro do memory — limpe. Não compacte histórico dentro do memory: mova para o history e apague do memory.

## History (obrigatório: 1 entrada por atividade, sem exceção)
Ao fim de cada atividade/sessão, **acrescente** (nunca substitua) um bloco:
```
## [DD/MM/AAAA HH:MM] -- <título da atividade>
- O que foi feito: <descrição objetiva>
- Commits: <hashes>
- Arquivos alterados: <lista>
- Decisões tomadas: <o que foi decidido e por quê>
- Resultado: CONCLUÍDO | PARCIAL | BLOQUEADO
- Lição (se houver): <só se for aprendizado novo>
```
Se a lição for um padrão reutilizável novo → copie também para o memory. Senão, fica só no history.
Decisão tomada sozinho (nomes, textos internos, escolha técnica) também é registrada no history.

## Checklist de aprendizado (obrigatório ao terminar)
1. Achei a causa raiz de um bug que pode se repetir? → memory do projeto.
2. Aprendi um padrão técnico aplicável a outros projetos? → memory do agente.
3. Há restrição/regra nova neste projeto? → memory do projeto.
4. Há configuração nova de deploy/infra? → memory do projeto.
5. O que fiz é só histórico (commit, arquivo, funcionalidade)? → só history.
Se 1 a 4 forem "não", o memory não precisa mudar, só o history. Se algum for "sim", atualize o memory ANTES de fechar.

## Memory do agente
OK: padrões técnicos reutilizáveis, lições genéricas, checklists, regras do agente.
NÃO: histórico de sessão, commits, arquivos mudados, funcionalidades por projeto — tudo isso vai no **history** do projeto. Dado de sessão/projeto NÃO vai no memory do agente.

## Fim de atividade
1. Atualizar o memory do PROJETO.
2. Se for agente: atualizar o memory do AGENTE (só conhecimento reutilizável).
3. Avisar: "Memory atualizado — pode dar /clear para liberar contexto".

## Critério de pronto
History com o bloco da atividade; memory com tudo o que orienta a próxima sessão, sem valor de segredo e com no máximo 300 linhas.

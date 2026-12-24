---
name: relatorio-seguranca-pdf
description: Gera relatório de auditoria de segurança em PDF (capa, resumo executivo com gráficos, achados detalhados, recomendações) e issues prontas para colar no GitHub, a partir dos achados da auditoria.
---

# Relatório de segurança em PDF + issues GitHub

## Quando usar

Após concluir a auditoria com a skill `auditoria-codigo-seguranca`. Recebe a lista de achados
e gera dois artefatos: o relatório em PDF e as issues em Markdown.

## Estrutura do relatório

### a) Capa
- Título: "Relatório de Auditoria de Segurança — \<nome do projeto\>"
- Data de geração
- Escopo auditado (pastas, arquivos, categorias verificadas)
- Nota metodológica: como cada categoria foi mapeada para a stack detectada

### b) Resumo executivo
- Total de achados por severidade
- Gráfico de rosca por severidade
- Gráfico de barras por categoria (Banco sem tranca / Permissão no navegador / IDOR / Chaves
  expostas / XSS / Dependências, e outras declaradas no `achados.json`)
- Reteste: corrigidos, regressões, novos e falsos positivos em relação à rodada anterior, por ID
- Paleta obrigatória: crítica `#B91C1C` · alta `#EA580C` · média `#D97706` · baixa `#2563EB`
  · ponto forte `#059669`

### c) Pontos fortes e fracos
- Pontos fortes: o que está protegido, com evidência de código
- Pontos fracos: os riscos centrais em linguagem executiva (sem jargão técnico excessivo)

### d) Tabela de achados detalhados por categoria
Colunas: ID | Severidade | Confiança | Origem | Arquivo:linha | Descrição | Estado
- ID estável `SEC-<PROJ>-NNN` e demais campos vêm de `00.<projeto>.documentation/seguranca/achados.json`
  (formato da skill `auditoria-codigo-seguranca`); o PDF não inventa ID nem renumera.
- Origem: introduzido / regressão / pré-existente. Estado: aberto / corrigido / verificado /
  falso-positivo / aceito.
- Chip de severidade colorido conforme paleta acima.
- Relatório de reteste: acrescente o resumo "corrigidos, regressões, novos, falsos positivos"
  em relação à rodada anterior, citando os IDs.

### e) Recomendações priorizadas
P1 (crítica/alta) → P2 (média) → P3 (baixa/informativa), com ação concreta por item. Achado de
confiança baixa (não reproduzido) não entra em P1 nem vira issue: vai numa seção "Indícios a
confirmar".

### f) Issues para o GitHub
Para cada achado acionável (confiança alta ou média), o texto completo de uma issue em Markdown, delimitado por:

```
--- ISSUE N ---
[conteúdo da issue]
--- FIM ISSUE N ---
```

Cada issue contém:
- Título: `[Segurança] SEC-<PROJ>-NNN <descrição curta da falha>`
- Labels sugeridas: `security` + severidade
- Descrição do problema e por que é explorável
- Evidência: arquivo:linha com trecho de código (mascarado)
- Impacto
- Sugestão de correção
- Critérios de aceite (checklist verificável)

Agrupe achados triviais relacionados numa issue única quando fizer sentido (ex.: vários defaults
de segredo no mesmo tema), para não gerar spam de issues.

## Geração do PDF — procedimento técnico

### 1. Preparar o ambiente isolado

O PDF e o script ficam em `00.<projeto>.documentation/seguranca/` (junto do `achados.json`); o
ambiente virtual fica fora de qualquer repositório, em `D:/temp/<projeto>/`. Nada é criado nos
repositórios de código.

```bash
mkdir -p D:/temp/<projeto>/relatorio-seg
cd D:/temp/<projeto>/relatorio-seg
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install reportlab matplotlib
```

Não instale nada globalmente. Se `reportlab` ou `matplotlib` não estiverem disponíveis e
houver `wkhtmltopdf`, `pandoc` ou Chrome headless no sistema, gere HTML→PDF por esse caminho.

### 2. Script gerador

Salve o script em `00.<projeto>.documentation/seguranca/gerar_relatorio.py`. O script deve:
1. **Ler** `00.<projeto>.documentation/seguranca/achados.json` (formato da skill
   `auditoria-codigo-seguranca`); nunca remontar ou renumerar os achados à mão.
2. Gerar o PDF em `00.<projeto>.documentation/seguranca/relatorio-auditoria-seguranca.pdf`.
3. Ser idempotente: rodar novamente sobrescreve o PDF anterior.
4. Aplicar o Mascaramento da skill `auditoria-codigo-seguranca` em todo texto impresso.

Achado lido do `achados.json` (campos da auditoria + 2 que só o relatório usa):
```python
{
    "id": "SEC-ABC-003",
    "titulo": "IDOR em GET /users/{id}",            # coluna Descrição
    "categoria": 3,                                 # 1 a 6 da auditoria, ou outra declarada
    "severidade": "alta",                           # critica|alta|media|baixa|informativa
    "confianca": "alta",                            # alta|media|baixa
    "origem": "pre-existente",                      # introduzido|regressao|pre-existente
    "local": "src/routes/users.py:42",              # coluna Arquivo:linha
    "cenario": "conta A lê o usuário da conta B trocando o id",
    "contraprova": "sem middleware de posse; filtro a jusante não existe",
    "estado": "aberto",
    "rodadas": [{"data": "AAAA-MM-DD", "modo": "AUDITAR", "commit": "abc1234", "estado": "aberto"}],
    "trecho": "user = db.get(id)",                 # só no relatório; mascarado
    "recomendacao": "filtrar pelo dono do recurso"  # só no relatório
}
```
No gráfico de barras por categoria, use as categorias que aparecem no arquivo (1 a 6 e outras).

### 3. Layout do PDF

- Páginas A4, margens 2 cm
- Cabeçalho: nome do relatório (esquerda) + número de página (direita)
- Rodapé: data de geração + "Confidencial"
- Fonte: Helvetica (ou DejaVu Sans se disponível para suporte a acentos)
- Tabelas com alternância de cor por linha para legibilidade

### 4. Verificação do PDF gerado

Após gerar, verifique:
- [ ] Número de páginas > 1 (relatório não ficou em branco)
- [ ] Gráficos de rosca e barras presentes e legíveis
- [ ] Tabela de achados com todos os itens, chips coloridos e as colunas ID, Confiança, Origem e Estado
- [ ] Nenhum valor de segredo ou dado pessoal no PDF (busca pelos 4 primeiros caracteres não acha o resto)
- [ ] Seção de issues delimitada e completa
- [ ] Acentuação correta em PT-BR (sem `?` ou caixas no lugar de acentos)

Se houver defeito visual, corrija o script e regenere antes de entregar.

### 5. Entrega

Relate ao final:
1. Caminho do PDF: `00.<projeto>.documentation/seguranca/relatorio-auditoria-seguranca.pdf`
2. Caminho do script: `00.<projeto>.documentation/seguranca/gerar_relatorio.py`
3. Lista de achados no chat por ID (arquivo por arquivo, linha por linha, mascarado)
4. Todos os outros arquivos gerados

## Pronto quando

O PDF existe, tem mais de uma página, os gráficos são legíveis, as tabelas cobrem todos os
achados com chips coloridos, e as issues estão completas e delimitadas no PDF e no chat.

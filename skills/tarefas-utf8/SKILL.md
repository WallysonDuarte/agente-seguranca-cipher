---
name: tarefas-utf8
description: Criar ou atualizar tarefa por HTTP preservando UTF-8 de ponta a ponta - serialização explícita, transporte seguro (curl --data-binary @arquivo), proibição de curl -d com acento, subprocess com encoding, servidor rejeitando UTF-8 inválido com 400, leitura de volta e os 4 casos de validação. Use ao criar ou atualizar tarefa via HTTP, mexer no watcher, no endpoint de tarefas ou em prompt que manda criar tarefa.
---

# Tarefas via HTTP: UTF-8 de ponta a ponta (regra -499999)

**Toda tarefa criada ou atualizada por HTTP TEM de preservar UTF-8 de ponta a ponta. Tarefa com `�`, `Ã` ou `Â` no título, descrição ou resultado está corrompida e NÃO pode ser marcada como concluída.**

## Quando usar
Ao criar/atualizar tarefa por HTTP, ao mexer no watcher ou em endpoint de tarefas e ao escrever prompt ou helper que manda um agente criar tarefa.

## Regras
1. **Serialize explicitamente em UTF-8:** cliente HTTP que envia bytes UTF-8, `json.dumps(..., ensure_ascii=False).encode('utf-8')`, ou arquivo JSON gravado em UTF-8 sem BOM.
2. **Proibido:** `curl -d "..."` ou `curl --data "..."` inline com texto não ASCII. O shell do Windows e a code page do PTY podem converter para CP1252 antes de o watcher receber.
3. **Transporte seguro no shell:** `curl --data-binary @<arquivo-json-utf8>`, um envelope base64 só ASCII decodificado pelo servidor, ou outro transporte cujos bytes não dependam da code page do terminal.
4. **Saída de subprocess:** todo `subprocess.run(..., text=True)` que lê texto de tarefa TEM de declarar `encoding='utf-8'` e uma política de erro explícita; nunca dependa do encoding padrão do Windows.
5. **Fronteira do servidor:** endpoints de tarefa TÊM de rejeitar UTF-8 malformado com uma resposta 400 clara. Nunca decodifique o corpo com `errors='replace'`, porque isso grava U+FFFD (`�`) em silêncio. Respostas JSON TÊM de declarar `Content-Type: application/json; charset=utf-8`.
6. **Leitura de volta:** depois de criar ou atualizar uma tarefa, leia de volta pela API e confira título, descrição e status. Qualquer `�`, `Ã` ou `Â` reprova a operação e exige correção antes de seguir.
7. **Instruções geradas:** todo prompt ou helper que manda um agente criar tarefa TEM de incluir a regra de transporte seguro acima e NÃO pode gerar payload não ASCII inline.

## Exemplo seguro
```python
import json, urllib.request
corpo = json.dumps({"titulo": "Revisão de ação", "descricao": "çãéõú"}, ensure_ascii=False).encode('utf-8')
req = urllib.request.Request(url, data=corpo, headers={"Content-Type": "application/json; charset=utf-8"})
```
```bash
curl --data-binary @D:/temp/<projeto>/tarefa.json -H "Content-Type: application/json; charset=utf-8" <url>
```

## Casos de validação obrigatórios
- Criar uma tarefa contendo `ç`, `ã`, `é`, `õ` e `ú`.
- Conferir o arquivo `.task` gravado e a resposta de `/tasks-overview`.
- Conferir a renderização no dashboard depois de um fetch novo.
- Enviar UTF-8 inválido e confirmar que o endpoint rejeita (400) em vez de gravar caracteres de substituição.

## Critério de pronto
Os 4 casos passaram e a tarefa lida de volta não tem `�`, `Ã` nem `Â`.

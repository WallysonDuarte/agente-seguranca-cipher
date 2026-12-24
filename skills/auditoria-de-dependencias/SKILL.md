---
name: auditoria-de-dependencias
description: Audita as dependências de cada gerenciador do projeto com a ferramenta oficial, corrige vulnerabilidades alcançáveis e registra antes, depois e residuais em laudo.
---

# Auditoria de dependências

## Quando usar

Antes de publicar, após atualizar pacote, em revisão periódica e quando um laudo apontar CVE de biblioteca.

## Procedimento

1. **Detectar os gerenciadores** pelos manifestos: `package.json`/lockfile, `*.csproj`, `pyproject.toml`, `go.mod`.
2. **Rodar a ferramenta oficial de cada um**, sem alterar nada ainda:
   - Node: `npm audit --omit=dev` (e `npm audit` completo para registrar o que só afeta o build).
   - .NET: `dotnet list package --vulnerable --include-transitive`.
3. **Confirmar cada alerta** no GitHub Advisory Database / NVD. Relatório de terceiros pode trazer CVE inexistente; o advisory real é a fonte de verdade.
4. **Medir alcançabilidade**: o trecho vulnerável é chamado em produção? Procure no código quem usa o pacote (ex.: `new XLWorkbook(stream)` sobre arquivo enviado pelo usuário = explorável). Dependência só de build ou sem uso = não explorável hoje.
5. **Classificar**:

| Nível | Critério |
|---|---|
| Crítica/Alta explorável | caminho de entrada do usuário chega ao trecho vulnerável |
| Alta sem caminho | severidade alta, sem uso alcançável: corrigir na janela |
| Média/Baixa | fila normal |
| Residual | sem versão corrigida publicada: risco aceito com dono e prazo |

6. **Corrigir** pela menor mudança: preferir versão corrigida da mesma linha (ex.: fixar `System.IO.Packaging` 8.0.1 por referência direta) a salto major. Para transitiva, fixar no projeto de infraestrutura.
7. **Reverificar**: build, testes e repetir a auditoria. Só declarar "0 vulnerabilidades" com a ferramenta rodada e a saída lida.
8. **Publicar** seguindo a regra de deploy do projeto e confirmar HTTP 200.

## Limites

- Ferramenta sem rede ou sem lockfile: auditoria parcial, declarada como parcial.
- O scanner do TrustSiteMonitor só vê bibliotecas expostas no site público; não substitui esta auditoria, que lê o repositório.
- Não rodar `npm audit fix --force` sem revisar: pode subir major e quebrar o build.

## Checklist

- [ ] Auditoria rodada em todos os manifestos (frontends, API, Worker)
- [ ] Cada alerta confirmado no advisory real
- [ ] Alcançabilidade verificada no código
- [ ] Altos exploráveis corrigidos e reauditados
- [ ] Residuais com dono e prazo
- [ ] Nenhum CVE citado sem advisory conferido

## Pronto quando

Auditoria reexecutada sem alto/crítico alcançável, build e testes verdes, e laudo com antes/depois e residuais registrados.

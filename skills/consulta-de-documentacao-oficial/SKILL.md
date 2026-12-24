---
name: consulta-de-documentacao-oficial
description: Antes de usar a API de uma biblioteca ou framework, confirma a versão instalada no projeto (package.json, csproj, lock) e consulta a documentação oficial dessa versão (site oficial, changelog, guia de migração, tipos instalados), registrando a fonte. Nunca confia na memória do modelo. Sem serviço externo de terceiros. Use antes de codar com Angular, .NET, Playwright, SDKs e qualquer dependência.
---

# Consulta de documentação oficial da versão instalada

A memória do modelo mistura versões e envelhece. API inexistente, renomeada ou depreciada vira erro de build, retrabalho na revisão pré-PR ou bug silencioso. Esta skill troca "eu lembro que é assim" por "a versão X diz isto, fonte Y".

## Quando usar

- Antes de escrever ou alterar código que chama API de biblioteca, framework, SDK ou CLI.
- Quando o build ou o teste falha com "não existe", "obsoleto", "deprecated" ou assinatura diferente.
- Ao seguir exemplo de blog, resposta antiga ou código de outro projeto.
- Antes de propor atualização de dependência (aí a consulta inclui o guia de migração).

## Procedimento

1. **Versão instalada, não a declarada.** Leia na ordem:
   - Node: o lock (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`) ou `npm ls <pacote>`; o `package.json` só mostra a faixa (`^17.0.0`).
   - .NET: `<PackageReference>` no `.csproj`, `Directory.Packages.props` ou `packages.lock.json`; `dotnet list package` para a resolvida; `global.json` e `dotnet --version` para o SDK; `<TargetFramework>` para a plataforma.
   - Python: `poetry.lock`, `uv.lock`, `requirements*.txt` com pin ou `pip show <pacote>` no ambiente do projeto.
   - CLI/ferramenta: `<ferramenta> --version` rodado no projeto.
   Anote: pacote, versão exata, arquivo de onde saiu.
2. **Fonte local primeiro (offline, sem enviar nada a ninguém):**
   - tipos e assinaturas instalados: `node_modules/<pacote>/**/*.d.ts`, documentação XML do NuGet no cache local de pacotes (raiz em `dotnet nuget locals global-packages --list`; dentro, `<pacote-em-minúsculas>/<versão>/lib/<tfm>/*.xml`), docstrings do pacote Python;
   - `README`, `CHANGELOG` e `MIGRATION` dentro do pacote instalado;
   - o site oficial está no manifesto do pacote: `homepage`/`repository` no `package.json`, `projectUrl`/`repository` no `.nuspec`, `Project-URL` nos metadados Python.
3. **Documentação oficial da versão** (site do próprio projeto, não blog nem resumo de terceiro):
   - use a documentação versionada (seletor de versão, subdomínio ou caminho com a versão); se o site só mostra a última versão, use as release notes / changelog da tag instalada e compare;
   - se a versão instalada é diferente da documentada, leia o guia de migração entre as duas para saber o que mudou;
   - para .NET, a referência de API permite escolher a versão do framework; para npm, a página do pacote no registro mostra versões e links oficiais.
   A consulta é só leitura (WebFetch/navegador). Busque pelo nome do pacote e da API; nunca cole na busca código do projeto, nome de cliente, caminho interno ou segredo.
4. **Conferir no código real.** Antes de usar, confirme que o símbolo existe nos tipos instalados (passo 2). Se a documentação e os tipos divergirem, valem os tipos instalados; registre a divergência.
5. **Registrar a fonte** no blueprint da atividade, seção de decisões técnicas:
   `Fonte: <pacote> <versão> — <URL ou caminho local> — consultado em <data> — <o que foi conferido>`.
   Para padrão que se repete no projeto (ex.: forma de declarar rota ou injeção de dependência), registre também no memory do projeto.
6. **Não atualizar dependência de carona.** Se a API desejada só existe em versão mais nova, pare: atualização é atividade própria (auditoria de dependências, build, testes, regressão). Use a API disponível na versão instalada ou registre a atualização como atividade pendente.
7. **Sem fonte oficial encontrada:** diga isso no blueprint, use só o que os tipos instalados confirmam e marque o trecho para revisão; nunca preencha com palpite.

## Serviços externos de documentação (Context7 e similares)

Serviços e servidores MCP remotos que entregam documentação recebem o nome da biblioteca e a pergunta feita, ou seja, enviam dados a terceiros. Ficam **desligados**. Só podem ser usados com autorização explícita do usuário, registrada no history, e mesmo assim nunca com código, nome de cliente, caminho interno ou segredo na consulta. Até lá, esta skill é o caminho.

## Checklist

- [ ] Versão exata lida no lock/arquivo do projeto (não na memória nem na faixa do `package.json`)
- [ ] Tipos/manifesto do pacote instalado conferidos localmente
- [ ] Documentação oficial da mesma versão (ou changelog/migração) consultada
- [ ] Símbolo confirmado nos tipos instalados
- [ ] Fonte registrada no blueprint (pacote, versão, URL ou caminho, data)
- [ ] Nenhuma dependência atualizada sem atividade própria
- [ ] Nenhum dado do projeto enviado em busca ou serviço externo

## Antipadrões

- "No Angular é assim" sem saber qual versão o projeto usa.
- Usar a documentação "latest" quando o projeto está em versão anterior.
- Copiar exemplo de blog, fórum ou resposta antiga sem conferir na fonte oficial.
- Trocar a versão da dependência para o exemplo funcionar.
- Habilitar MCP ou plugin remoto de documentação sem autorização do usuário.
- Colar trecho de código do cliente num buscador para "achar a API certa".

## Critério de pronto

- Toda API nova ou alterada na atividade tem a fonte registrada no blueprint com versão e data.
- Build de produção com 0 erros e 0 avisos novos de API obsoleta causados pela mudança.
- Nenhuma dependência mudou de versão fora de atividade própria.

# Estado atual

Data: 2026-11-28 | Etapa: preparação da SPEC-001 para aprovação

## Decisões e entregas

- Java 25 LTS confirmado pelo proprietário como JDK do projeto e runtime do backend; registrado em AGENTS.md, PROJECT.md, arquitetura, workflow, bootstrap e SPEC-001.
- `.gitignore` criado para Gradle/Kotlin, Android, IDEs, configuração local, credenciais e arquivos de execução. Wrapper, catálogos, contratos, specs, migrações e exemplos `.env` permanecem versionáveis.
- Pacote proposto em `specs/001-project-foundation/`: plano, pesquisa com fontes oficiais, modelo mínimo, OpenAPI/fixtures, tarefas rastreáveis, quickstart e checklist. ADRs 004 e 007 propostos para módulos e compartilhamento.
- Constituição e SPEC-001 continuam sem aprovação registrada. Nenhum código de produto, dependência, instalação, wrapper, Makefile, CI ou deploy realizado.

## Evidências executadas

- Leitura dos documentos normativos, Git e spec; `git status --short --branch` inicial: `main...origin/main`, árvore limpa, HEAD `3351555`.
- `git check-ignore --no-index -q`, via Python: 46 verificações passaram (30 caminhos ignorados, 16 preservados), incluindo exemplos `.env`, wrapper e fontes.
- Verificação documental via Python: 23 arquivos Markdown sem referências à antiga versão Java; 16 destinos de links locais existem. Sintaxe de 9 arquivos JSON e 4 referências internas OpenAPI conferidas. Validação formal OpenAPI/JSON Schema não executada.
- `git diff --check`: saída vazia, código 0. Inspeção adicional dos 33 arquivos de texto, incluindo novos não rastreados: sem espaços finais ou falta de newline final.
- Inspeção de SO/CPU/RAM, versões e comandos locais; resultados e fontes em [research.md](../../specs/001-project-foundation/research.md).
- `java -version`: Java 27 ativo; JDK 25 não encontrado entre as instalações locais inspecionadas. Java 25 registrado como requisito, ainda não configurado no ambiente.
- Docker CLI/Compose presentes; acesso ao daemon negado. SDK/ADB/emulador presentes; consulta de dispositivos bloqueada ao abrir listener. `curl` para fonte oficial falhou por DNS; ferramenta web permitiu consulta documental.

## Estado Git e próximo passo

Trabalho mantido na árvore atual para preparação documental; nenhuma alteração anterior de terceiros encontrada. Escopo do versionamento: `.gitignore`, requisitos Java 25, planejamento e `docs/status/`. Em 2026-11-28 o proprietário solicitou commit e push para o remoto existente `origin`, branch `main`. Essa autorização de versionamento não altera o gate de aprovação funcional. O resultado dos comandos Git será informado no encerramento da operação. Limitações em [known-issues.md](known-issues.md); sequência de retomada em [next-actions.md](next-actions.md).

Não há build/teste da aplicação executável nesta etapa. Aprovação do planejamento é necessária pelo gate explícito da SPEC-001 antes de implementar.

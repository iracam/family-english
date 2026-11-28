# Engenharia agentic — SDD + Superpowers

## Autoridade e governança
Constituição normativa → spec aprovada → ADRs e contratos → plano → tarefas → código. Se houver conflito, registrar e resolver antes de implementar. O humano é product owner; agente decide detalhes reversíveis, pede aprovação para mudança de escopo, risco relevante, decisão irreversível, credenciais, custos ou destruição. Não exigir aprovação por classe ou arquivo.

## Fluxo por funcionalidade
| Etapa | Ferramenta / artefato | Gate |
|---|---|---|
| Descoberta | Superpowers brainstorming | Necessidade e alternativas claras |
| Requisitos | Spec Kit specify/clarify | Spec e critérios aprovados |
| Projeto | plan, research, ADR, contratos | Compatibilidade e riscos avaliados |
| Decomposição | tasks, checklist, analyze | Tarefas rastreáveis e consistentes |
| Implementação detalhada | Superpowers writing-plans | Plano subordinado à spec |
| Isolamento | using-git-worktrees | Baseline limpa e testes iniciais |
| Execução | subagent-driven-development ou executing-plans | RED, GREEN, REFACTOR |
| Depuração | systematic-debugging | Causa raiz demonstrada |
| Revisão | requesting-code-review | Conformidade e qualidade separadas |
| Encerramento | verification-before-completion + verificação SDD | Evidências e integração |

Verificar comandos/skills realmente disponíveis na versão e no harness instalado; não inventar comandos. Se existir recurso converge ou equivalente, avaliar e usar conforme documentação. Se não houver subagentes, executar papéis em etapas separadas. Spec Kit é fonte de requisitos e planejamento macro; Superpowers detalha implementação sem reescrever a spec.

## Artefatos
Cada spec: spec.md (histórias, FR/NFR e critérios), plan.md, research.md, data-model.md, contracts/, quickstart.md, tasks.md, checklists/. IDs estáveis e matriz requisito → tarefa → teste. ADRs em docs/adr/ com contexto, alternativas, decisão, status, consequências. docs/status/{current-state,known-issues,next-actions}.md atualizado ao terminar cada etapa. Commits pequenos, worktrees independentes, revisão antes de merge; não sobrescrever trabalho externo. Não duplicar arquivos de planejamento sem necessidade.

## Ambiente operável pelo agente
Linux, Git, JDK 25 LTS, Gradle Wrapper, Android SDK, ADB, Docker, PostgreSQL, curl, Logcat, emulador ou aparelho físico. Java 25 é requisito confirmado pelo proprietário para o JDK do projeto e runtime do backend. Inspecionar antes de alterar; registrar versões e compatibilidade. IDE opcional; CLI reproduzível. Não solicitar privilégios desnecessários. Configuração por .env.example sem segredos. Preferir aparelho físico para validar áudio e offline; não alegar teste em hardware inexistente.

## Interfaces de automação propostas
`make bootstrap`, `make doctor`, `make infra-up`, `make infra-down`, `make server-run`, `make server-test`, `make android-build`, `make android-install`, `make android-test`, `make android-logcat`, `make contracts-test`, `make ai-eval`, `make lint`, `make verify`, `make backup`. Implementar conforme fase, documentar os que ainda não existem; comandos falham explicitamente quando pré-requisito ausente. CI executa build, testes, análise estática e contratos; teste IA real separado.

## Papéis possíveis
Orquestrador controla dependências e integração; arquiteto ADRs; backend Spring; Android Compose; contratos compartilhados; QA; IA e evals; segurança; DevOps. Paralelizar apenas tarefas independentes com ownership de arquivos. Revisão crítica em contexto separado.

## Referências oficiais a consultar no bootstrap
- https://github.com/github/spec-kit
- https://github.com/obra/superpowers
- https://spring.io/projects/spring-boot
- https://spring.io/projects/spring-modulith
- https://docs.spring.io/spring-ai/reference/
- https://kotlinlang.org/docs/home.html
- https://kotlinlang.org/multiplatform/
- https://developer.android.com/compose
- https://developer.android.com/topic/architecture/data-layer/offline-first
- https://github.com/k2-fsa/sherpa-onnx
- https://testcontainers.com/
- https://github.com/open-spaced-repetition
- https://www.coe.int/en/web/common-european-framework-reference-languages

As referências são pontos de partida; versões e recursos específicos ainda precisam de validação no ambiente do harness.

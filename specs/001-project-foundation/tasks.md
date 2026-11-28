# SPEC-001 — Tarefas e rastreabilidade

Status: propostas; nenhuma tarefa funcional implementada. Dependências seguem a ordem abaixo; cada tarefa deverá registrar evidência e revisão.

| ID | Entrega | Requisitos | Dependência | Verificação planejada |
|---|---|---|---|---|
| T001 | Registrar aprovação da constituição/spec/plano, finalizar patches da matriz e integração Spec Kit | FR-001, FR-010 | Aprovação humana | Checklists, inventário real de ferramentas e versões |
| T002 | Preparar isolamento, JDK 25, wrapper verificado, catálogo e módulos mínimos | FR-001 | T001 | `./gradlew --version`, build JVM sem SDK; ausência de versões dinâmicas |
| T003 | Implementar diagnóstico CLI e documentação de pré-requisitos | US-001, FR-008 | T002 | `make doctor` informa ferramenta ausente e retorna erro acionável; `bootstrap` não usa sudo nem altera JDK global |
| T004 | Validar contrato e fixtures de health/diagnóstico | FR-004, FR-007, NFR-001 | T002 | RED/GREEN para respostas válidas/inválidas, versão ausente, status incoerente e ausência de campos sensíveis |
| T005 | PostgreSQL/Compose, migração inicial e servidor Spring Boot | FR-002, FR-003, FR-004 | T004 | RED/GREEN HTTP/Testcontainers; 200/UP com banco; 503/DOWN sem banco; recuperação e histórico Flyway |
| T006 | Repository e ViewModel Android com timeout, cancelamento e retry | FR-005, FR-006, NFR-002 | T004 | RED/GREEN de 200, 503, transporte, payload inválido, cinco segundos, cancelamento e retry concorrente |
| T007 | Tela Compose acessível e rede debug/release | FR-005, FR-006, NFR-003 | T006 | RED/GREEN Compose para quatro estados e retry; inspeção de manifestos mesclados e URL release |
| T008 | Automatizar infra, servidor, Android, contratos, lint e verify | FR-008 | T003, T005, T007 | Executar targets do quickstart; falhar sem pré-requisitos, sem engolir falhas |
| T009 | CI e teste de arquitetura do monorepo | FR-009, NFR-001 | T008 | Build/testes/lint/contratos, dependências acíclicas e proibição de dependência servidor↔Android; execução remota só com evidência |
| T010 | Smoke real em emulador ou USB, indisponibilidade e recuperação | FR-003, FR-006, NFR-002 | T008 | ADB, captura de estados e logs sem dados privados; recuperação por retry após queda de rede/servidor |
| T011 | Revisar conformidade e qualidade em etapas separadas; atualizar evidências e docs/status | FR-010, todos os NFR | T009, T010 | Critérios Gherkin da spec e checklist; declarar itens não executados sem marcar a fundação concluída |

## Disciplina de execução

Detalhar cada tarefa funcional em passos TDD depois da aprovação do plano. Registrar comandos e saídas reais; teste de contrato não substitui teste de integração, e UI com fake não substitui comunicação real.

`make verify` deve executar verificações JVM, contratos e Android disponíveis no ambiente documentado, falhando se um pré-requisito obrigatório estiver ausente. Instrumentação terá comando próprio e evidência explícita; não ocultar sua ausência atrás de verificação parcial.

Fora desta lista: identidade, currículo, Room produtivo, exercícios, IA, voz, sync e deploy. Aprovação da fundação não autoriza avançar nessas entregas.

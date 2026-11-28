# Arquitetura e stack

## Decisões principais
Monorepo, monólito modular, Android nativo. Compartilhamento seletivo Kotlin puro/KMP sujeito a prova de compatibilidade. O domínio não depende de LLM, Android SDK, Spring, Room ou Hibernate nos módulos compartilhados. Não compartilhar entidades de persistência.

```mermaid
flowchart TD
 A[Android Compose] --> R[Room e motor local]
 R <-->|REST / sync| B[Spring Boot modular]
 A <-->|SSE para respostas| B
 B --> P[PostgreSQL]
 B --> M[Armazenamento de mídia]
 B --> J[Jobs persistentes]
 B --> G[Gateway Spring AI]
 G --> L[LLM / STT / TTS]
 S[Contratos e regras Kotlin] -.-> A
 S -.-> B
```

## Stack proposta
| Camada | Componentes |
|---|---|
| JVM | Kotlin, Java 25 LTS (confirmado pelo proprietário), Gradle Kotlin DSL, wrapper e version catalog |
| Servidor | Spring Boot, MVC, Modulith, Security, Data JPA/Hibernate, Validation, Actuator, Jackson Kotlin, Springdoc OpenAPI |
| IA | Spring AI, adaptadores de provedores, saídas estruturadas, tool calling |
| Dados | PostgreSQL, Flyway, JSONB para payloads dinâmicos |
| Jobs | PostgreSQL + JobRunr após avaliação, ou fila persistente própria mínima |
| Android | Kotlin, Compose, Material 3, Navigation, ViewModel, StateFlow, Coroutines, Room, DataStore, WorkManager, Hilt, Retrofit/OkHttp, Kotlinx Serialization, Media3, Coil |
| Voz | Android TTS/STT, Sherpa-ONNX opcional, adaptadores de serviços remotos |
| Testes | JUnit, Kotest quando útil, MockK, Testcontainers, ArchUnit/Modulith, Robolectric, Compose UI Test, instrumentação, Macrobenchmark |
| Infra | Docker Compose, Caddy, filesystem ou armazenamento S3 compatível, GitHub Actions, Micrometer, OpenTelemetry |

Fixar versões estáveis após verificar documentação e matriz de compatibilidade; não assumir que Java, Gradle, AGP, Kotlin, Spring Boot e Spring AI compartilham versões compatíveis. Redis, pgvector, Prometheus/Grafana, Ollama/llama.cpp somente mediante necessidade. Sem Kubernetes, Kafka ou microsserviços no MVP.

Java 25 é requisito do projeto, confirmado em 2026-11-28: usar JDK 25 para o build e Java 25 no backend. A configuração de bytecode Android deve respeitar D8/ART e não pressupor disponibilidade de APIs Java SE 25 no dispositivo. Fixar toolchains explicitamente; não usar automaticamente o JDK global da máquina.

## Repositório
```
android/                     # app e features
server/                      # monólito Spring Boot
shared/                      # contracts, exercise-model, scoring, review, sync
contracts/                   # OpenAPI, JSON Schema, fixtures
specs/                       # requisitos, planos, tarefas
.specify/memory/             # constituição
docs/adr/                    # decisões arquiteturais
docs/status/                 # estado, problemas, próximas ações
infra/ scripts/ tests/ ai-evals/ .github/
AGENTS.md PROJECT.md README.md Makefile .env.example
```

## Módulos de negócio
| Módulo | Responsabilidade |
|---|---|
| identity | Contas, autenticação, dispositivos |
| family | Famílias, associações, permissões |
| learner | Perfil pedagógico |
| curriculum | Objetivos e pré-requisitos |
| assessment | Diagnóstico e avaliações |
| learning | Planos, lições, sessões |
| exercise | Atividades e tentativas |
| vocabulary | Palavras e expressões |
| review | Agendamento de revisão |
| pedagogy | Evidências, domínio, memória |
| tutor | Orquestração IA |
| conversation | Diálogos |
| speech | STT, TTS, avaliação fonética |
| challenge | Missões familiares |
| gamification | XP, metas, conquistas |
| sync | Push, pull, idempotência |
| media | Arquivos, pacotes |
| notification | Lembretes |
| audit | Auditoria |
| administration | Administração técnica |

Organizar por domínio; cada módulo expõe API pública/fachada e eventos; application coordena casos de uso; domain define invariantes; infrastructure implementa persistência e adaptadores. Proibir acesso a repositório interno de outro módulo. Verificar ciclos e limites em CI. Evitar camadas vazias ou abstrações especulativas. Android organizado por feature e componentes core; UI lê Room via repository e ViewModel, nunca HTTP direto para conteúdo local.

## Modelo conceitual
- Identidade: UserAccount, Family, FamilyMembership, LearnerProfile, Device, ConsentRecord.
- Currículo: LearningObjective, ObjectivePrerequisite, SkillMastery, Assessment.
- Aprendizagem: LearningPlan, DailyPlan, Lesson, Activity, ActivityRevision, ActivityAttempt, LearningSession.
- Vocabulário: VocabularyItem, LearnerVocabulary, ReviewState, ReviewEvent.
- Tutor: Conversation, ConversationMessage, PedagogicalObservation, AiExecution, PromptVersion.
- Família: FamilyChallenge, ChallengeParticipant, Achievement, XpLedger.
- Infra: LearningPackage, MediaAsset, SyncEvent, BackgroundJob, AuditEvent.

Family 1:N Membership; Membership associa conta e perfil conforme política de autenticação; perfil possui planos, tentativas, estados de habilidade e revisões; lição referencia revisões imutáveis de atividades; objetivo possui grafo acíclico de pré-requisitos. Tentativa referencia aluno e revisão exata. XP derivado de eventos com chave única. Usar UUID, timestamps UTC, chaves estrangeiras, índices por família/aluno/cursor e constraints. Definir DDL e política de exclusão em cada spec. JSONB para conteúdo polimórfico, não para substituir relacionamentos.

## API inicial (proposta)
Prefixo `/api/v1`. OpenAPI e JSON Schema versionados; erros Problem Details; paginação e autorização explícitas; datas ISO 8601 UTC.

| Método | Rota | Uso |
|---|---|---|
| POST | /auth/login, /auth/refresh | Sessão |
| GET | /families/{id}, /families/{id}/members | Família |
| POST | /families/{id}/members | Adicionar membro |
| GET | /learners/{id}/profile, /daily-plan*, /progress*, /reviews* | Perfil e aprendizagem |
| POST | /assessments | Iniciar avaliação |
| GET | /lessons/{id} | Lição |
| POST | /attempts | Tentativa online; mesmo caso de uso do sync |
| GET | /packages/available, /packages/{id}/manifest | Conteúdo offline |
| POST | /sync/push | Eventos |
| GET | /sync/pull | Delta por cursor |
| POST | /conversations, /conversations/{id}/messages | Tutor |
| GET | /conversations/{id}/stream | SSE |
| POST | /speech/transcriptions, /speech/synthesis | Voz |
| GET | /families/{id}/challenges | Desafios |
| POST | /challenges/{id}/complete | Concluir missão |

* Rotas sob `/learners/{id}`. Não criar dois caminhos independentes de pontuação para tentativas online/offline. SSE com IDs e reconexão quando necessário; WebSocket somente após demanda bidirecional real.

## Jobs e implantação
Jobs duráveis: gerar plano, preencher estoque, validar atividades, sintetizar áudio, montar pacote, avaliar respostas abertas, recalcular domínio, gerar desafios, limpar mídia. Estados pending/running/succeeded/failed, lease, retry limitado, backoff e chave idempotente. Transação/outbox quando necessária para não perder gatilhos. Não depender somente de @Async/@Scheduled.

Docker Compose: Caddy HTTPS -> Spring Boot -> PostgreSQL e volume de mídia. Acesso externo a IA por adaptadores. Ambientes local/test/staging/production. Segredos fora do Git. Logs estruturados, métricas, health/readiness sem detalhes sensíveis públicos. Backups de banco e mídia não regenerável; testar restauração. Não exigir infraestrutura paga para testes normais.

## ADRs a formalizar
001 Kotlin; 002 Spring Boot; 003 Compose; 004 monorepo; 005 Modulith; 006 PostgreSQL; 007 compartilhamento seletivo; 008 offline-first; 009 sincronização; 010 contratos; 011 Spring AI; 012 memória pedagógica; 013 núcleo determinístico; 014 currículo CEFR; 015 revisão espaçada; 016 Compose deployment; 017 SDD/Superpowers/TDD; 018 AI evals; 019 jobs; 020 privacidade. Cada ADR: contexto, alternativas, decisão, consequências, status e condições de revisão.

# Family English — pacote de concepção v0.1

Proposta de plataforma familiar de ensino de inglês, Android nativo e backend Kotlin/Spring Boot. Este pacote contém especificações iniciais, não código executável.

## Como iniciar
1. Leia `PROJECT.md` e `docs/architecture.md`.
2. Copie este pacote para um repositório Git novo.
3. Entregue `BOOTSTRAP-PROMPT.md` ao harness (Codex ou equivalente).
4. Aprove o plano da fundação antes da implementação.

## Índice
- `PROJECT.md`: visão, requisitos e roadmap.
- `docs/architecture.md`: stack, módulos, persistência, API e infraestrutura.
- `docs/learning-ai.md`: currículo, exercícios, IA, voz e família.
- `docs/offline-sync.md`: protocolos e invariantes offline.
- `docs/security-quality.md`: segurança, testes, avaliação e operação.
- `docs/agent-workflow.md`: SDD, Superpowers, ADRs e fluxo agentic.
- `.specify/memory/constitution.md`: constituição proposta.
- `AGENTS.md`: instruções permanentes aos agentes.
- `specs/001-project-foundation/spec.md`: primeira especificação.
- `BOOTSTRAP-PROMPT.md`: prompt inicial para o harness.

Status: proposta para aprovação. Versões de dependências, capacidades do dispositivo, qualidade pedagógica e integração de voz ainda não foram verificadas. Não há implantação nem testes executados neste pacote.

## Preparação iniciada em 2026-11-28

Java 25 LTS é requisito confirmado pelo proprietário para o JDK do projeto e runtime do backend. O `.gitignore` já cobre arquivos locais e gerados, preservando wrapper, contratos e exemplos de configuração.

O [plano da SPEC-001](specs/001-project-foundation/plan.md) reúne escopo, contrato de diagnóstico, matriz proposta e gate de aprovação antes de código. Consulte o [estado atual](docs/status/current-state.md), as [limitações](docs/status/known-issues.md) e as [próximas ações](docs/status/next-actions.md). Os comandos do quickstart são planejados e ainda não existem; nenhum build ou teste da aplicação foi executado.

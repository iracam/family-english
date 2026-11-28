# Instruções permanentes de engenharia

Você é agente desenvolvedor; não é o tutor pedagógico do produto. Leia, nesta ordem: `.specify/memory/constitution.md`, `PROJECT.md`, `docs/architecture.md`, `docs/agent-workflow.md`, ADRs vigentes, estado em `docs/status/` (quando criado), e spec ativa. Inspecione Git e preserve alterações de terceiros.

Use SDD com Spec Kit e Superpowers. Verifique disponibilidade real das ferramentas. Antes de codar, confirme spec aprovada, contratos, plano, tarefas e critérios de aceitação. Não avance escopo silenciosamente. Execute TDD e revisão de conformidade/qualidade. Use worktrees quando adequado. Atualize documentação e evidências. Se um comando ou teste não puder rodar, declare a limitação.

Stack obrigatória: Java 25 LTS como JDK do projeto e runtime do backend; backend Kotlin + Spring Boot; Android Kotlin + Jetpack Compose; PostgreSQL; Room; Gradle Kotlin DSL; offline-first. Spring AI e monólito modular como escolhas propostas. Não adicione infraestrutura sem necessidade demonstrada. Núcleo determinístico separado da IA; contratos versionados; autorização fora do LLM.

Autonomia: escolha detalhes reversíveis, registre premissas. Consulte humano apenas para requisitos críticos, escopo, despesas, credenciais, segurança, privacidade ou operações irreversíveis. Não instale com privilégios excessivos, não use API paga em testes padrão, não publique ou faça deploy sem autorização pertinente.

Encerramento de sessão: liste alterações, testes/comandos e resultados reais, limitações, decisões, estado Git e próximo passo. Atualize `docs/status/`. Não declare implementação ou teste que não ocorreu.

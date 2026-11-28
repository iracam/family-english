# SPEC-001 — Fundação do projeto
Status: rascunho para aprovação | Prioridade: P1

## Objetivo
Demonstrar que agentes conseguem construir, testar, executar e manter backend e Android no mesmo projeto, com infraestrutura local reproduzível e comunicação básica. Não implementar identidade real, currículo, IA, voz ou motor pedagógico nesta fase.

## Histórias
- US-001: Como agente, quero preparar e diagnosticar o ambiente por CLI, para retomar o trabalho sem dependência de IDE.
- US-002: Como agente, quero executar servidor e PostgreSQL locais, para verificar integração e migrações.
- US-003: Como proprietário, quero abrir um app Android e visualizar o estado da conexão, para confirmar integração de ponta a ponta.
- US-004: Como mantenedor, quero CI e documentação, para detectar regressões e transferir contexto entre agentes.

## Requisitos
| ID | Requisito | Evidência esperada |
|---|---|---|
| FR-001 | Monorepo, JDK 25 LTS e Gradle Wrapper com versões fixadas | Build em checkout limpo com Java 25 |
| FR-002 | Kotlin/Spring Boot mínimo | Teste e execução JVM |
| FR-003 | PostgreSQL em Compose e Flyway inicial | Integração Testcontainers / smoke |
| FR-004 | Endpoint health e contrato de diagnóstico sem dados sensíveis | Teste HTTP e schema |
| FR-005 | Android Compose com estado loading/online/offline/error e retry | Compose UI test |
| FR-006 | Comunicação HTTP Android-servidor em ambiente de desenvolvimento | Teste em emulador/aparelho quando disponível |
| FR-007 | Avaliar módulo Kotlin compartilhado, implementar mínimo se aprovado | ADR e teste paridade |
| FR-008 | Comandos bootstrap/doctor/infra/build/test/verify documentados | Execução registrada |
| FR-009 | CI para build, testes e verificações arquiteturais iniciais | Workflow verificável |
| FR-010 | Constituição, ADRs, README, docs/status e matriz rastreável | Revisão de artefatos |
| NFR-001 | Sem segredo ou API paga nos testes | Inspeção e CI |
| NFR-002 | UI não trava sem rede; timeout e erro explícito | Teste falha de conexão |
| NFR-003 | HTTP não seguro permitido somente em configuração local debug, se necessário | Inspeção de configuração release |

## Critérios Gherkin
```gherkin
Scenario: Servidor local saudável
  Given o ambiente de desenvolvimento está preparado
  When a infraestrutura e o servidor são iniciados
  Then o banco aceita conexão e a migração é aplicada
  And o endpoint de health responde com status esperado

Scenario: Android conectado
  Given o servidor está acessível pelo dispositivo de teste
  When o aplicativo inicia a verificação de conexão
  Then a interface exibe o estado online

Scenario: Android desconectado
  Given o aplicativo está aberto
  When a rede ou o servidor fica indisponível
  Then a interface exibe estado offline ou erro apropriado
  And permanece responsiva e oferece nova tentativa
  When a conexão retorna e a tentativa é repetida
  Then o estado online é recuperado

Scenario: Reprodutibilidade
  Given um checkout limpo com pré-requisitos documentados
  When os comandos de verificação são executados
  Then build e testes terminam com status verificável
  And nenhuma credencial externa é necessária
```

## Fora de escopo
Login de produção, famílias reais, conteúdo pedagógico, contratos definitivos de atividades, sincronização de tentativas, IA real, publicação APK e deploy produção. Não confundir demonstração de conectividade com implementação offline-first completa.

## Gate de planejamento
Antes de implementar: pesquisar compatibilidade, ADR de compartilhamento e módulos, definir protocolo de health, estratégia de rede em emulador/aparelho, plan.md, tasks.md e matriz requisito/teste; obter aprovação. Depois: executar TDD, revisão e evidências. Se hardware ou CI remoto indisponível, declarar teste não executado; não simular conclusão.

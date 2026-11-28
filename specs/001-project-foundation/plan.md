# SPEC-001 — Plano da fundação

Status: proposta para aprovação | Data: 2026-11-28

## Escopo e autoridade

Implementar somente a fatia de conectividade descrita na [spec](spec.md): build reproduzível, servidor Kotlin/Spring Boot, PostgreSQL/Flyway, diagnóstico HTTP, Android Compose, automação e CI. Java 25 LTS foi confirmado pelo proprietário. Constituição e SPEC-001 continuam propostas; este plano não registra aprovação implícita dos demais requisitos.

O pedido de início autoriza preparação e higiene do repositório. O gate de planejamento da SPEC-001 exige aprovação antes de implementar a aplicação. Não há código, wrapper, Makefile ou workflow implementados nesta etapa.

## Abordagem proposta

Recomenda-se um monorepo com build Gradle raiz, módulos `:server` e `:android:app`, contratos declarativos versionados e dependências entre módulos verificadas. Não criar módulos de negócio vazios. [ADR-004](../../docs/adr/004-monorepo-modular.md) e [ADR-007](../../docs/adr/007-kotlin-sharing.md) detalham as decisões propostas.

Alternativas consideradas: builds independentes dentro do monorepo isolam configuração do SDK, mas duplicam wrapper e catálogo; KMP desde o início prepara outros alvos, mas não atende a uma necessidade desta fase. O build raiz deverá permitir tarefas JVM sem SDK Android, incluindo o módulo Android apenas quando o SDK estiver disponível e falhando explicitamente se uma tarefa Android for solicitada sem ele. Validar esse comportamento em checkout limpo.

## Compatibilidade

A [pesquisa](research.md) registra fontes e limites das verificações. Candidatos para implementação: JDK 25, Gradle 9.5.0, Kotlin/Compose Compiler 2.4.21, Spring Boot 4.1.3, AGP 9.3.1, Compose BOM 2026.09.00 e PostgreSQL 18.7. São escolhas propostas, não dependências já resolvidas ou builds validados. Antes do primeiro código, verificar patches corretivos das linhas selecionadas, fixar distribuição/patch do JDK, checksum do wrapper, versões transitivas e digest da imagem do banco. Não usar versões dinâmicas, snapshots ou `latest`.

JDK de build e runtime do backend: 25. Backend com alvo JVM 25. Android com JDK de build 25 e alvo de bytecode inicialmente 17, sujeito ao teste AGP/D8; não compartilhar bytecode JVM 25 com Android. Não usar o Java 27 global como substituto automático. Não instalar Spring AI ou Spring Modulith nesta fase; compatibilidade futura não equivale a autorização para adicioná-los.

## Contrato e servidor

- Contrato proposto: [OpenAPI v1](contracts/openapi.json); exemplos em `contracts/fixtures/`.
- `GET /actuator/health`: resumo `UP`/`DOWN`, sem detalhes, HTTP 200/503 conforme disponibilidade do banco.
- `GET /api/v1/diagnostics`: `schemaVersion: 1` e estado agregado `UP`/`DOWN`, HTTP 200/503. A prontidão considera banco e migração aplicada. Nenhum identificador de máquina, versão interna, credencial ou dado pessoal na resposta.
- Migração inicial cria somente o schema `foundation`; Flyway mantém seu histórico. Sem entidade pedagógica fictícia ou dados pessoais. Não substituir PostgreSQL por H2 para alegar integração.
- Servidor local em loopback por padrão; banco com volume nomeado e publicação apenas em loopback. Credenciais de desenvolvimento via `.env` não versionado, com placeholders em `.env.example`.
- Actuator expõe somente health; proibir detalhes e outros endpoints administrativos na configuração padrão.

## Android e rede

Tela única em pt-BR: estado de conexão e botão de nova tentativa. Repository de diagnóstico HTTP → ViewModel/StateFlow → Compose. Não há conteúdo pedagógico nem confirmação de progresso nesta fase; Room permanece obrigatório quando existir conteúdo local, sem banco vazio nesta demonstração.

Estados: `loading` durante requisição; `online` para HTTP 200 com resposta válida `UP`; `offline` para falha de transporte, DNS ou timeout; `error` para HTTP não saudável ou contrato inválido. Prazo total de cinco segundos por tentativa; erro acessível, sem stack trace na UI. Retry manual sem requisições concorrentes; trabalho de rede fora da thread principal. Testar cancelamento e retorno após falha.

Debug no emulador: `http://10.0.2.2:8080/`. Aparelho USB: `adb reverse tcp:8080 tcp:8080` e `http://127.0.0.1:8080/`. URL configurável no build debug. Permissão de cleartext restrita ao manifesto/configuração debug. Release não usa URL HTTP e não habilita cleartext. Não abrir a rede local para testes sem necessidade.

## Execução e aceitação

Ordem, dependências e rastreabilidade em [tasks.md](tasks.md). Após aprovação: detalhar a execução com Superpowers writing-plans e TDD; criar isolamento quando começar código. Nesta preparação documental, manter a árvore atual, inicialmente limpa, preservando o trabalho existente.

Para cada comportamento funcional: demonstrar falha do teste, implementar o mínimo, executar novamente e refatorar mantendo os testes. Testes de contrato compartilham fixtures; testes HTTP usam PostgreSQL real via Testcontainers; testes Android cobrem estados, timeout, retry e renderização. CI separa verificação JVM/contratos e build/lint/testes Android; instrumentação precisa de emulador ou aparelho e evidência própria. Nunca classificar teste ausente como aprovado.

Concluir somente após revisão separada de conformidade e qualidade, atualização dos [checklists](checklists/readiness.md), comandos e resultados em `docs/status/`. Não avançar à SPEC-002 nem publicar APK/deploy automaticamente.

## Aprovação solicitada

Aprovar a constituição proposta e a SPEC-001 com este plano, contratos, ADRs e tarefas para iniciar sua implementação. Pontos centrais: somente conectividade nesta fase; monorepo modular mínimo; compartilhamento Kotlin produtivo adiado até existir regra real; Java 25 obrigatório. Correções de patch compatíveis são detalhes reversíveis e devem ser registradas antes do build.

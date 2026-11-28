# ADR-004 — Monorepo modular mínimo

Status: proposto | Data: 2026-11-28 | Escopo: SPEC-001

## Contexto

Backend Kotlin/Spring Boot e Android Kotlin/Compose precisam de contratos rastreáveis e builds reproduzíveis. Java 25 é requisito confirmado; a fundação precisa demonstrar integração sem criar previamente todos os módulos do produto.

## Alternativas

- Build Gradle raiz com catálogo e wrapper únicos: centraliza versões e contratos; requer evitar dependência obrigatória de SDK para tarefas JVM.
- Builds Gradle separados: isolam o SDK, mas duplicam configuração e exigem manter os builds alinhados.

## Decisão proposta

Build raiz com `:server` e `:android:app`, contratos fora dos módulos e limites verificados por testes de arquitetura. Incluir Android condicionalmente à disponibilidade de SDK e dar erro claro em tarefa Android sem SDK. Kotlin JVM puro será introduzido apenas com necessidade concreta. Não criar módulos de domínio vazios, dependência servidor↔Android ou entidades compartilhadas de persistência.

## Consequências e revisão

Um catálogo de versões e wrapper, com teste obrigatório de build JVM sem SDK. CI separa jobs JVM e Android. Revisar a decisão se o plugin Android impedir isolamento real ou se a configuração condicional esconder falhas; preferir builds explícitos separados a mascarar erros.

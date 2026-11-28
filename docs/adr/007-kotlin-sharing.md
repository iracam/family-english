# ADR-007 — Compartilhamento Kotlin orientado por necessidade

Status: proposto | Data: 2026-11-28 | Escopo: SPEC-001 / FR-007

## Contexto

O domínio futuro exige paridade determinística entre servidor e Android. A fundação só precisa de um diagnóstico HTTP; não há regra de negócio a compartilhar. O backend usará alvo JVM 25, incompatível como artefato direto para Android.

## Alternativas

- Compartilhar contrato JSON e fixtures, com DTOs pequenos por plataforma: verifica interoperabilidade sem novo módulo produtivo.
- Módulo Kotlin JVM puro com bytecode compatível com Android: apropriado quando surgirem regras determinísticas, sem Spring, Android SDK, Room ou Hibernate.
- Kotlin Multiplatform: útil para outros alvos; acrescenta configuração sem necessidade comprovada nesta fase.

## Decisão proposta

Na SPEC-001, compartilhar OpenAPI e fixtures e verificar serialização/leitura em ambas as plataformas. Não criar módulo `shared` vazio. Introduzir Kotlin JVM puro com alvo de bytecode compatível com Android quando houver uma regra real na spec de exercícios/contratos. Não interpretar a aprovação deste ADR como aprovação de KMP.

## Consequências e revisão

Dois DTOs mínimos são aceitáveis enquanto o contrato for a fonte de verdade e houver teste de paridade. Reavaliar no primeiro comportamento determinístico compartilhado ou novo alvo. Bibliotecas compartilhadas deverão usar JDK de build 25 com alvo próprio adequado aos consumidores, separado do alvo JVM 25 do servidor.

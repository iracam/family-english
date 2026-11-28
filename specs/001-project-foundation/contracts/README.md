# Contrato de diagnóstico v1

Status: proposta para aprovação. [OpenAPI](openapi.json) é a fonte dos formatos HTTP; não há endpoint implementado.

| Operação/resposta | Fixture | Schema |
|---|---|---|
| Health 200 | `fixtures/health-up.json` | Healthy |
| Health 503 | `fixtures/health-down.json` | Unhealthy |
| Diagnostics 200 | `fixtures/diagnostic-up.json` | ReadyDiagnostic |
| Diagnostics 503 | `fixtures/diagnostic-down.json` | UnavailableDiagnostic |

Fixtures `invalid-*` devem ser rejeitadas pelos schemas de diagnóstico. Também testar incompatibilidade entre HTTP e corpo: HTTP 200 com `DOWN` e HTTP 503 com `UP` não são respostas válidas. O contrato é estrito nesta versão; mudança de formato exige atualizar contrato, consumidores e fixtures juntos e avaliar compatibilidade/versionamento.

Nesta preparação, validar sintaxe JSON e referências internas não equivale a validar OpenAPI/JSON Schema. A suíte formal de contrato, incluindo validação negativa e paridade JVM/Android, pertence à tarefa T004.

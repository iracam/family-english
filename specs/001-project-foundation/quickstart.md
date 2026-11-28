# SPEC-001 — Quickstart planejado

Status: proposta. **Os comandos abaixo ainda não existem no projeto**; não são instruções executáveis nesta etapa.

## Pré-requisitos previstos

JDK 25, Git, GNU Make, rede para distribuições/dependências, Docker com Compose e socket acessível. Para Android: SDK compatível com AGP e bibliotecas escolhidas, build-tools, licenças, ADB e emulador/aparelho para instrumentação. Usar Gradle Wrapper, sem exigir Gradle global.

## Interface a implementar

| Comando planejado | Resultado esperado |
|---|---|
| `make doctor` | Diagnóstico explícito de JDK 25, Docker, SDK, ADB, rede e ferramentas |
| `make bootstrap` | Preparar o projeto com versões fixadas, preservando configuração global |
| `make infra-up` / `make infra-down` | Iniciar/parar PostgreSQL local, preservando volume |
| `make server-run` | Servidor com configuração local; PostgreSQL necessário |
| `make server-test` | Testes JVM e integração PostgreSQL; Docker necessário |
| `make contracts-test` | Fixtures positivas/negativas e paridade de contrato |
| `make android-build` | APK debug e verificação de build release sem publicar |
| `make android-test` | Testes JVM Android; instrumentação em target separado documentado |
| `make android-install` / `make android-logcat` | Instalação debug e logs de dispositivo autorizado |
| `make lint` / `make verify` | Análise estática e verificações automatizadas; falha explícita se faltar requisito |

## Smoke planejado

1. Rodar doctor/bootstrap, configurar `.env` a partir de `.env.example`, subir banco e servidor.
2. Confirmar `/actuator/health` e `/api/v1/diagnostics`: HTTP 200, `UP` e nenhum detalhe sensível.
3. Emulador usa `http://10.0.2.2:8080/`. USB usa `adb reverse tcp:8080 tcp:8080` e loopback no aparelho. Apenas debug aceita HTTP.
4. Abrir app, observar loading/online; tornar servidor/rede indisponível, conferir offline/error e UI responsiva; restaurar e repetir para recuperar online.
5. Parar banco mantendo servidor, conferir HTTP 503/DOWN; restaurar e conferir recuperação.
6. Executar testes, builds e lint; registrar comandos, ambiente e resultados em `docs/status/`. Execução remota de CI e instrumentação são evidências separadas.

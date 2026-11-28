# SPEC-001 — Pesquisa e diagnóstico

Data: 2026-11-28. Pesquisa documental não substitui resolução de dependências, compilação ou teste em dispositivo.

## Ambiente observado

| Item | Evidência real | Implicação |
|---|---|---|
| Git | 2.56.0; `main` em `3351555`, árvore inicialmente limpa | Nenhuma alteração prévia de terceiros encontrada |
| Sistema | Linux x86_64; Intel i5-8400, 6 CPUs; aproximadamente 15 GiB RAM | Capacidade observada, sem benchmark |
| Java | `java -version`: Temurin 27.0.1.1+4; instalações locais inspecionadas somente da linha 27 | JDK 25 ainda precisa ser provisionado/selecionado |
| Gradle | Comando global ausente; wrapper inexistente | Criar wrapper oficial depois da aprovação |
| Android | SDK presente, plataforma `android-37.0`, build-tools 36.0.0, imagem API 36, AVD `dev_pixel` | Confirmar compileSdk/API e licenças ao implementar |
| ADB | 37.0.1; `adb devices -l` falhou ao abrir listener: operação não permitida | Nenhum aparelho ou emulador validado nesta sessão |
| Docker | CLI 29.9.2; Compose 5.6.1; `docker info` recebeu permission denied no socket | Integração e Testcontainers não executáveis no sandbox atual |
| PostgreSQL | Cliente `psql` 18.6 | Não demonstra servidor PostgreSQL em execução |
| Automação | Git, uv 0.12.10, curl, GNU Make 4.4.1 e Python presentes | Nenhum comando `make` do projeto existe ainda |
| Rede do shell | `curl -I --max-time 10` para raw.githubusercontent.com falhou com código 6: DNS | Downloads/instalações não realizados; pesquisa feita com ferramenta web |

## Ferramentas SDD e Superpowers

O [Spec Kit oficial](https://github.com/github/spec-kit) foi consultado: o fluxo inclui constitution, specify, plan, tasks, implement e converge, além de clarify/checklist/analyze. O CLI `specify` não foi encontrado no PATH; não há templates, scripts ou comandos Spec Kit locais além da constituição. Nenhuma dessas invocações foi executada. `converge` existe na documentação consultada, mas não está disponível como ferramenta instalada nesta sessão.

Os artefatos desta pasta foram preparados diretamente, seguindo a organização SDD do repositório; isso não equivale a executar o CLI. Após disponibilizar rede, verificar a instalação oficial, fixar uma versão e integrar ao projeto existente preservando a constituição e a SPEC-001; não rodar inicialização com sobrescrita indiscriminada.

[Superpowers oficial](https://github.com/obra/superpowers) consultado. O catálogo da sessão disponibiliza skills 7.0.1. Foram lidas using-superpowers, brainstorming e verification-before-completion. As skills de planos, execução, TDD e revisão estão no catálogo, mas sua leitura e execução permanecem para a implementação aprovada. Não reinstalar um plugin já disponível.

## Matriz proposta

| Componente | Candidato | Base e limite |
|---|---|---|
| JDK/runtime backend | Java 25 LTS | Requisito confirmado pelo proprietário; distribuição/patch ainda não fixados |
| Gradle Wrapper | 9.5.0 | Java 25 tem suporte a partir de Gradle 9.1.0 na [matriz oficial](https://docs.gradle.org/current/userguide/compatibility.html); [release 9.5.0](https://docs.gradle.org/9.5.0/release-notes.html) consultada |
| Kotlin | 2.4.21 | [Matriz KGP](https://kotlinlang.org/docs/gradle-configure-project.html): linha 2.4.20–2.4.21 suporta Gradle até 9.7.0 e AGP até 9.3.1; compilação local pendente |
| Spring Boot | 4.1.3 | [Requisitos oficiais](https://docs.spring.io/spring-boot/4.1/system-requirements.html) incluem Java 25 e Gradle 9.x; versão estável da linha 4.1, não alegação de última versão |
| Android Gradle Plugin | 9.3.1 | [Linha 9.3](https://developer.android.com/build/releases/agp-9-3-0-release-notes): Gradle 9.5.0, build-tools 36.0.0; candidata dentro da matriz KGP. Há patches posteriores: avaliar correções e compatibilidade antes de fixar o build |
| Compose Compiler | 2.4.21 | [Compose/Kotlin](https://developer.android.com/jetpack/androidx/releases/compose-kotlin): usar plugin Compose correspondente ao Kotlin |
| Compose BOM | 2026.09.00 | Versão estável exemplificada na [documentação oficial](https://developer.android.com/develop/ui/compose/bom); resolver bibliotecas necessárias e seus requisitos de SDK na implementação |
| PostgreSQL | 18.7 | Linha suportada e patch listado na [política oficial](https://www.postgresql.org/support/versioning/); verificar imagem e fixar digest no Compose |
| Flyway e driver JDBC | BOM do Spring Boot selecionado | Verificar suporte à versão PostgreSQL ao resolver o build; registrar versões efetivas |
| Spring Modulith | Não adicionar na SPEC-001 | [Matriz oficial](https://docs.spring.io/spring-modulith/reference/appendix.html) consultada; adotar teste arquitetural mínimo sem afirmar compatibilidade não comprovada |
| Spring AI | Não adicionar na SPEC-001 | [Documentação](https://docs.spring.io/spring-ai/reference/getting-started.html) relaciona a linha 2.0.x a Boot 4.0/4.1; reavaliar na spec de IA |

Inferência: os candidatos de build têm interseção documental para JDK 25, mas essa combinação ainda não passou por build. AGP 9 tem [Kotlin integrado](https://developer.android.com/build/migrate-to-built-in-kotlin): não aplicar `org.jetbrains.kotlin.android`; fixar KGP por plugins Kotlin JVM/Compose na raiz e conferir o grafo resolvido. Android usa bytecode compatível com D8/ART, separado do alvo JVM 25 do servidor.

## Decisões pendentes de evidência

- Resolver dependências com JDK 25, verificar SDK exigido e compilar debug e release antes de afirmar compatibilidade.
- Validar Flyway/PostgreSQL em container, readiness com banco indisponível e recuperação.
- Confirmar build JVM sem SDK e teste de paridade das fixtures sem módulo Kotlin compartilhado de produção.
- Instalar/configurar o Spec Kit somente com rede e sem sobrescrever artefatos existentes.
- Acesso Docker/ADB e CI remoto continuam não verificados; não alterar permissões do host como solução automática.

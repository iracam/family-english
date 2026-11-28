# Segurança, testes e operação

## Segurança e privacidade
Spring Security, HTTPS, access tokens curtos, refresh rotativo/revogável, hash de senha adequado, Android Keystore para proteção de credenciais. Papéis SYSTEM_ADMIN, FAMILY_ADMIN, ADULT_LEARNER, CHILD_LEARNER e SERVICE; autorização por recurso, família e aluno. Conta autenticável separada do perfil pedagógico. Isolamento obrigatório também em mídia, jobs, cache, sync e ferramentas de IA. Testar acesso cruzado e revogação. Não registrar tokens, senhas, gravações ou conversas completas em logs.

Menores: conteúdo adequado à idade, consentimento e controle de responsável, restrições de conversa livre, limites de uso, ausência de contato externo desconhecido, publicidade ou solicitação desnecessária de dados. Implementar proteção mínima antes de permitir perfis infantis. Adultos têm privacidade própria. Coleta mínima e retenção configurável, exclusão/exportação e política para dispositivos offline, backups e provedores. Avaliar LGPD e obrigações aplicáveis antes de expansão. Não enviar áudio a provedor sem autorização. Dados de aluno são não confiáveis para prompts; autorização fora do modelo. Segredos externos ao Git. Operações destrutivas e despesas externas requerem autorização.

## Pirâmide de testes
- Unitários/property-based: regras de correção, XP, agendamento, estados e invariantes.
- Arquitetura: Modulith/ArchUnit e proibição de dependências indevidas.
- Contratos: fixtures positivas e negativas, versões e paridade Android/JVM.
- Integração: Testcontainers PostgreSQL, migrações Flyway, transações e HTTP.
- Android: Room, WorkManager, Robolectric, Compose UI Test, instrumentados e ADB.
- E2E: identidade, lição, sync, acesso cruzado, falhas e recuperação.
- Segurança: autorização por objeto, tokens, arquivos, injection e limites.
- Desempenho: benchmarks em dispositivo e carga definidos; registrar ambiente.

## AI evals
Estrutura `ai-evals/{datasets,rubrics,runners,fixtures,reports}`. Datasets de gramática, vocabulário, nível, conversação, desafios familiares, segurança infantil e prompt injection. Métricas: validade estrutural, correção de gabarito, adequação ao objetivo e idade, dificuldade, clareza, diversidade, latência, custo e taxa de rejeição. Testes determinísticos e mock por padrão. Execução real de modelos separada, com orçamento aprovado e dataset sem dados privados. Guardar versão do prompt/modelo/dataset. Avaliação por LLM não substitui revisão humana de amostras nem prova qualidade pedagógica. Bloquear conteúdo estruturalmente inválido; limites de qualidade devem ser definidos antes da publicação automática.

## Definition of Done
Critérios de aceitação rastreados a testes; build e testes reais com evidências; contratos, migrações e documentação atualizados; revisão de conformidade e de qualidade separadas; regressões e riscos conhecidos registrados; nenhuma alegação de teste executado sem evidência. Cobertura proposta 90% núcleo determinístico, sem testes artificiais apenas para atingir métrica.

## Operação
Actuator, logs estruturados, Micrometer e OpenTelemetry conforme necessidade. Monitorar latência HTTP, falhas, banco, fila, sync, crashes, mídia, custo/tokens IA, rejeições e tempo de jobs. Métricas de aprendizagem agregadas e autorizadas. Deploy via Compose, Caddy, PostgreSQL e volume mídia; health/readiness; migrações controladas; backup consistente de banco e mídia, restauração testada; rollback documentado. Ambientes local/test/staging/production. CI sem chaves pagas; segredos por ambiente; produção sem endpoints administrativos públicos.

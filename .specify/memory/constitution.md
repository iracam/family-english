# Constituição Family English
Versão proposta 0.1 — sujeita à aprovação do product owner.

I. Specification First. Toda mudança funcional possui especificação, critérios verificáveis e rastreabilidade.

II. Test First. Regras de negócio seguem TDD; demonstrar RED, GREEN e REFACTOR quando aplicável. Não remover testes para mascarar falhas.

III. Offline First. Conteúdo local não depende da rede. Persistência antes de confirmação; sync durável e idempotente.

IV. Contract First. Interfaces e formatos versionados, validados, com estratégia de compatibilidade e migração.

V. Modular Architecture. Limites explícitos e verificados; dependências acíclicas; módulos compartilhados sem dependências de plataforma.

VI. Deterministic Core. Não usar IA para decisões solucionáveis por algoritmos determinísticos. Resultados reproduzíveis e explicáveis.

VII. AI Isolation. Provedores desacoplados; saída não confiável validada; ferramentas restritas e autorizadas fora do modelo.

VIII. Privacy by Design. Minimização, isolamento, consentimento, retenção e exclusão; nenhum segredo em Git.

IX. Child Safety. Proteção adequada à idade desde a criação de perfil; sem exposição a desconhecidos, conteúdo inadequado ou coleta desnecessária.

X. Reproducibility. Versões fixadas, wrapper, scripts e CI; ambiente verificável.

XI. Observability. Operações importantes rastreáveis sem exposição de dados pessoais ou segredos.

XII. Simplicity. Monólito modular inicialmente; complexidade exige justificativa em ADR.

XIII. Documentation. Código, contratos, specs, ADRs e estado operacional mantidos juntos.

XIV. Verification. Não declarar conclusão sem evidência de build/teste/revisão. Não inventar resultados ou alterar critérios para ocultar erros.

XV. Human Governance. Humano aprova mudanças de escopo, decisões críticas, custos e ações irreversíveis; detalhes técnicos reversíveis ficam a cargo dos agentes.

## Emendas
Propor texto, justificativa, impacto sobre specs e contratos e estratégia de migração. Obter aprovação do product owner, versionar e atualizar artefatos afetados antes de implementar.

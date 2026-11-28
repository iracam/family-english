# Próximas ações

1. Revisar e aprovar constituição, SPEC-001 e [plano da fundação](../../specs/001-project-foundation/plan.md), com contratos, ADRs e tarefas. Java 25 já está confirmado pelo proprietário; não pedir nova aprovação dessa escolha.
2. Após aprovação, usar Superpowers writing-plans para detalhar a execução subordinada à spec e registrar o gate atendido. Preparar isolamento para código conforme estado Git, preservando as mudanças documentais.
3. Selecionar JDK 25 e resolver acesso a downloads/Docker/ADB no ambiente autorizado. Fixar versões finais, patches, wrapper e checksum, imagem PostgreSQL por digest; verificar compatibilidade em build real.
4. Configurar Spec Kit para o projeto existente com versão fixa, verificar comandos reais e converge, sem sobrescrever a constituição ou substituir a spec preparada.
5. Executar T002–T011 com TDD, testes de contrato, PostgreSQL real e Android; revisar conformidade e qualidade, registrar evidências e limitações.
6. Atualizar README com comandos realmente disponíveis. Não avançar para identidade, IA ou publicação/deploy nesta aprovação.

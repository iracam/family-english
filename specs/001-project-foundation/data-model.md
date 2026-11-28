# SPEC-001 — Modelo mínimo proposto

Status: proposta para aprovação. Nenhuma migração executada.

Não há entidades de negócio nesta fase. PostgreSQL terá somente o schema `foundation` criado pela primeira migração e o histórico de migrações mantido pelo Flyway. A localização do histórico deve ser configurada explicitamente; a primeira migração não pode depender de tabela criada por ela para iniciar o Flyway.

Prontidão depende de conexão real com PostgreSQL e migração concluída. Não criar usuário, família, aluno ou tabela de teste persistente para demonstrar conectividade.

O contrato de diagnóstico é efêmero: `schemaVersion` inteiro constante 1 e `status` em `UP`/`DOWN`. Android mantém estado da requisição em ViewModel/StateFlow, sem persistir um estado `online` como prova de conectividade após reinício. Room será introduzido com o primeiro dado local de negócio e sua spec/migração correspondente.

Dados locais de desenvolvimento ficam em volume nomeado do Compose, com credenciais em `.env`. `infra-down` deverá preservar volumes; destruição de dados exige ação explícita autorizada.

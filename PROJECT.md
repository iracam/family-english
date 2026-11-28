# Family English — visão e requisitos

Versão 0.1 | 2026-11-28 | Proposta

## Missão
Construir uma escola familiar inteligente: currículo estruturado, instrutor pessoal por IA, atividades dinâmicas, conversação e missões coletivas, com continuidade offline. A IA pedagógica funciona dentro do produto; o agente de engenharia constrói o produto inteiro. O humano é proprietário do produto, aprova decisões críticas e valida a experiência.

## Decisões confirmadas pelo proprietário
- 2026-11-28: Java 25 LTS como JDK do projeto e runtime do backend. Os demais itens identificados como proposta continuam sujeitos aos respectivos gates.

## Requisitos de produto
| ID | Capacidade | Critério essencial |
|---|---|---|
| P-01 | Identidade e família | Perfis independentes, papéis e segregação de dados |
| P-02 | Avaliação | Perfil por habilidade, nível inicial e evidências de evolução |
| P-03 | Currículo | Objetivos versionados com pré-requisitos, alinhamento CEFR |
| P-04 | Plano adaptativo | Seleção de objetivos, revisão e atividades conforme evidências |
| P-05 | Exercícios | Renderizadores nativos para contratos versionados |
| P-06 | Offline | Baixar, executar, corrigir objetivamente e registrar sem rede |
| P-07 | Sincronização | Eventos duráveis e idempotentes; convergência entre aparelhos |
| P-08 | IA | Geração, validação, planejamento e avaliação de conteúdo |
| P-09 | Tutor | Conversação por texto e voz; feedback explicativo |
| P-10 | Vocabulário | Repetição espaçada e prática contextual |
| P-11 | Família | Missões coletivas adaptadas a cada participante |
| P-12 | Progresso | Metas, XP, conquistas e indicadores por habilidade |
| P-13 | Privacidade | Consentimento, controle de acesso, exclusão e retenção |
| P-14 | Operação | Implantação reproduzível, backup, observabilidade e recuperação |

## Experiência
Aluno: início com plano do dia, revisão, lições, tutor, família e evolução. Responsável: gerenciamento de integrantes, permissões, metas e indicadores autorizados. A interface deve ser acessível, com TalkBack, contraste, texto escalável, feedback que não dependa somente de cor e alternativas para exercícios de áudio. Gamificação cooperativa, sem punição por erros, anúncios ou compra de vidas.

## Premissas propostas (não aprovadas)
Nome Family English; interface pt-BR; inglês en-US; crianças e adultos com níveis distintos; currículo MVP Pré-A1–A2, ampliável a C2; 15 minutos diários configuráveis; Android 10+; APK privado; self-hosted; sete dias de conteúdo offline; provedor IA configurável. Não há necessidade comercial inicial. Retenção de gravações mínima. Confirmar idades, objetivos e dispositivos antes das respectivas funcionalidades.

## Roadmap SDD
| Fase | Specs propostas | Marco |
|---|---|---|
| 0 | 001 project-foundation | Build, CI, health, Android comunica com servidor |
| 1 | 002 identity-family; 003 learner-profile | Família e aluno autenticados |
| 2 | 004 activity-contract; 005 offline-exercise-engine; 006 learning-package; 007 synchronization | Lição executada sem rede e sincronizada |
| 3 | 008 curriculum; 009 assessment; 010 vocabulary-review; 011 learning-plan | Trilha estruturada e revisões |
| 4 | 012 ai-provider-gateway; 013 ai-content-generation; 014 pedagogical-memory | IA gera lição válida e adapta próxima |
| 5 | 015 text-conversation; 016 speech-services; 017 voice-conversation | Tutor por turnos |
| 6 | 018 family-challenges; 019 gamification; 020 progress-dashboard; 021 parental-controls | Experiência familiar completa |
| 7 | 022 production-hardening | Segurança e recuperação verificadas |
| 8 | Futuras specs | Voz em tempo real, modelos locais, outros idiomas |

A ordem é proposta; controles mínimos de privacidade e proteção infantil são pré-requisitos desde 002, não adiados para 021. Cada fase entrega uma fatia vertical; não construir todo o backend antes do Android.

## Metas não funcionais propostas
Sete dias de conteúdo; nenhuma perda de progresso confirmado em falhas recuperáveis; nenhum efeito duplicado de reenvio; correção objetiva <100 ms e abertura local <1 s em dispositivo de referência; API comum P95 <500 ms em carga de referência a definir; 100% das atividades publicadas estruturalmente válidas; meta de cobertura 90% no núcleo determinístico (não substitui qualidade de testes); isolamento entre famílias obrigatório. Medir antes de declarar atingidas.

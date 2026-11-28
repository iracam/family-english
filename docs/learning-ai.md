# Motor pedagógico, atividades e inteligência artificial

## Currículo e avaliação
CEFR Pré-A1, A1, A2, B1, B2, C1, C2 como referência, não certificação. MVP Pré-A1–A2 proposto. Objetivos pequenos, versionados, com pré-requisitos acíclicos. Exemplo: pronomes → to be e vocabulário básico → frases afirmativas → negativas e perguntas. O agente seleciona e contextualiza objetivos existentes; não inventa currículo a cada sessão.

Avaliar separadamente leitura, escrita, escuta, fala, vocabulário, gramática, pronúncia e retenção. Guardar evidências por tentativa: objetivo, dificuldade, resposta, ajuda, resultado, duração, versão e instante. Não inferir domínio de uma única resposta. Perfil inclui confiança e evidências insuficientes. Evolução deve ser explicável. Revisão espaçada (avaliar FSRS e licença/implementação) determinística, com estado versionado, relógio injetável e testes.

## Motor de exercícios
Registro de renderizadores Android por tipo e versão. O LLM produz dados, não código executável. Contrato contém activityId, revision, schemaVersion, tipo, idioma, nível, objetivos, dificuldade, duração, conteúdo, estratégia de avaliação, respostas aceitas, explicação e referências de mídia.

| Tipo | Operação offline |
|---|---|
| MULTIPLE_CHOICE, TRUE_FALSE | Completa |
| WORD_ORDER, FILL_BLANK, MATCH_PAIRS | Completa |
| IMAGE_SELECTION, FLASHCARD | Completa com mídia local |
| LISTEN_SELECT, DICTATION, READING | Completa com mídia e regras locais |
| DIALOGUE_TREE, STORY | Completa com caminhos previamente baixados |
| SPEAK_REPEAT, TRANSLATION, WRITING | Parcial; feedback aberto pendente |
| ROLEPLAY | Guiado offline, livre online |
| AI_CONVERSATION | Online |
| FAMILY_MISSION | Instruções e registro offline; progresso coletivo após sync |

Exemplo de contrato ilustrativo:
```json
{
  "schemaVersion": 1,
  "activityId": "act-001",
  "revision": 1,
  "type": "WORD_ORDER",
  "level": "A1",
  "locale": "pt-BR",
  "targetLanguage": "en-US",
  "objectiveIds": ["grammar.simple-present.affirmative"],
  "difficulty": 2,
  "estimatedSeconds": 30,
  "offlineCapable": true,
  "instruction": "Organize a frase em inglês",
  "content": {
    "prompt": "Eu estudo inglês todos os dias.",
    "tokens": [{"id":"t1","text":"English"},{"id":"t2","text":"I"},{"id":"t3","text":"every"},{"id":"t4","text":"study"},{"id":"t5","text":"day"}]
  },
  "evaluation": {"strategy":"TOKEN_SEQUENCE","acceptedAnswers":[["t2","t4","t1","t3","t5"]]},
  "feedback": {"explanation":"O presente simples expressa hábitos."}
}
```
IDs dos tokens permitem palavras repetidas. Validar schema, referências, mídia, cardinalidade, respostas e compatibilidade com renderizador. Regras de normalização devem ser explícitas por tipo; não penalizar variações corretas. Núcleo Kotlin compartilhado ou fixtures equivalentes garante paridade entre Android e servidor. Estratégias: exata, alternativas aceitas, sequência, normalização, palavras-chave, semântica, rubricas e avaliação fonética. Resposta aberta fica pendente quando não houver avaliador disponível; nunca inventar feedback.

## Arquitetura do agente pedagógico
Spring AI integra modelos e ferramentas; orquestrador próprio controla estado, autorização, validação e workflows. Inicialmente um processo com papéis especializados, não enxame de agentes.

| Papel | Entrada | Saída |
|---|---|---|
| Diagnosticador | Evidências | Perfil e lacunas |
| Planejador | Objetivos, domínio, tempo | Plano versionado |
| Gerador | Objetivo, contrato, contexto | Atividades |
| Revisor | Atividade e rubrica | Aceitar/rejeitar com motivos |
| Avaliador | Resposta aberta e rubrica | Feedback e evidência |
| Tutor | Diálogo e objetivo | Próximo turno |
| Coordenador familiar | Contexto permitido de participantes | Missão diferenciada |

Ferramentas de leitura: getLearnerProfile, getLearningObjectives, getSkillMastery, getRecentAttempts, getVocabularyMastery, getReviewSchedule, getLearningPreferences, getAvailableExerciseTypes, getFamilyLearningContext. Escrita apenas por propostas: proposeLearningPlan, proposeActivity, proposeFamilyChallenge, submitPedagogicalAssessment. Servidor valida autorização e invariantes antes de efetivar. Sem SQL, shell, segredos ou acesso livre a outros perfis. Contexto limitado por aluno e finalidade, resistente a prompt injection.

### Pipeline de conteúdo
1. Selecionar objetivo elegível e dificuldade.
2. Montar contexto mínimo e prompt versionado.
3. Solicitar saída estruturada com timeout e orçamento.
4. Validar schema, regras semânticas e adequação etária.
5. Revisar coerência e respostas; rejeitar contradições.
6. Tentar correção limitada ou usar conteúdo aprovado existente.
7. Persistir revisão imutável, evidência de validação e proveniência.
8. Gerar mídia e publicar somente pacote íntegro e compatível.
9. Consumir tentativas e atualizar próxima seleção.

### Memória
Perfil (interesses, objetivos, nível, tempo), conhecimento (habilidades, vocabulário, erros), episódica (tentativas, sessões) e conversacional (turnos e resumos relevantes). PostgreSQL é fonte de verdade. Contexto compacto, sem histórico integral a cada chamada; resumo não substitui evidência original. Alterações de domínio devem ser rastreáveis.

### Provedores e custo
Interfaces internas para chat, structured output, streaming, STT e TTS. Adaptadores Spring AI quando suportados; provedores OpenAI, Gemini, Anthropic ou modelos locais conforme capacidades. Não pressupor equivalência de ferramentas entre provedores. Modelo econômico para geração simples; baixa latência para tutor; modelos mais capazes para avaliações complexas. Correção objetiva e agendamento sem IA. Quotas por aluno/família, orçamento mensal, registro de custo/tokens, cache somente quando autorizado, retry limitado, circuit breaker e fallback configurado. Mock determinístico para CI, sem APIs pagas.

## Voz
STT, LLM e TTS são serviços distintos. Inicialmente turnos: pergunta → gravação voluntária → transcrição → interpretação/feedback → resposta sintetizada. Áudio de lições pré-gerado; TTS Android ou Sherpa-ONNX após prova real. STT local depende de aparelho/modelo e idioma. Permitir digitação e áudio baixado como alternativa. Gravação offline só será enviada posteriormente com autorização. Sem avaliação fonética confiável, limitar feedback à transcrição; não atribuir nota de pronúncia com base apenas em STT. Voz em tempo real (VAD, interrupção e streaming) em fase futura.

## Família e gamificação
Missões cooperativas como English Dinner (cada nível recebe frases/objetivos próprios), Treasure Hunt, Movie Time, Family Quiz, Story Together, Shopping Day, English Hour e Weekly Mission. Participantes podem trabalhar offline; agregado após sync. XP por eventos únicos, metas e conquistas sem penalização artificial. Adultos não expõem automaticamente conversas privadas a outros membros. Menores com controles e conteúdo apropriado desde a fundação de identidade.

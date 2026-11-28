# Offline-first e sincronização

## Invariantes
Room é fonte de leitura da UI. O servidor é autoridade para dados compartilhados, permissões, pontuação final e conteúdo publicado. Uma tentativa só é apresentada como confirmada localmente após transação Room que grava tentativa, estado e outbox. Sincronização não bloqueia lições disponíveis. Sem rede, mostrar status e limitações; nunca simular resposta de IA.

## Pacotes
Manifesto: packageId, learnerId, curriculumVersion, schemaVersion, minimumAppVersion, versões das atividades, objetivos, planos, vocabulário, regras de avaliação, revisões e lista de mídias com tamanho e SHA-256. Sete dias como meta inicial configurável. Baixar para staging, verificar integridade e compatibilidade, instalar atomicamente; manter pacote antigo funcional até sucesso. Retomar downloads quando suportado ou reiniciar com segurança. Política de espaço, expiração e remoção sem apagar tentativas pendentes. Se faltar mídia, disponibilizar alternativas compatíveis ou marcar atividade indisponível. Não exigir rede para abrir conteúdo autorizado já armazenado dentro da política offline.

## Protocolo proposto
`POST /api/v1/sync/push`: lote limitado, cada evento com UUID, deviceId, learnerId, schemaVersion, occurredAt, tipo, payload. Resposta por evento: accepted, duplicate, rejected ou retryable, com código e motivo. Acknowledgement somente após commit. Autenticação vincula dispositivo e aluno; nunca confiar nos IDs declarados pelo cliente.

```json
{
  "eventId":"a2b66968-893b-453a-b516-168cf0719390",
  "deviceId":"device-001",
  "learnerId":"learner-001",
  "type":"ACTIVITY_COMPLETED",
  "schemaVersion":1,
  "occurredAt":"2026-11-28T14:30:00Z",
  "payload":{"activityId":"act-001","activityRevision":1,"attemptId":"attempt-001","answer":["t2","t4","t1","t3","t5"],"durationMs":24500}
}
```
Servidor recalcula pontuação objetiva usando revisão imutável e resposta original; score do cliente nunca é autoridade. Unique constraints para eventos e tentativas, transação entre deduplicação, efeitos de domínio e change log. Mesmo eventId com payload diferente é conflito, não sucesso. Retry com jitter/backoff; falhas definitivas permanecem diagnosticáveis. WorkManager com trabalho único e constraints de rede; tentativa imediata em foreground quando conveniente. Não prometer execução imediata de background Android.

`GET /api/v1/sync/pull?cursor=...`: cursor opaco emitido pelo servidor, escopo por perfil/dispositivo, deltas paginados incluindo tombstones. Aplicar lote e cursor juntos na mesma transação Room. Cursor expirado exige resnapshot sem apagar outbox. Não resolver conflitos só com relógio do celular. Reautenticação e revogação respeitam política de acesso offline definida na spec de identidade.

| Dado | Resolução |
|---|---|
| Tentativa | Imutável; deduplicar por identificador |
| XP | Ledger único derivado de tentativa elegível; política de repetição explícita |
| Perfil | Revisão otimista, conflito informado |
| Família, currículo | Servidor autoritativo |
| Atividade | Revisão imutável |
| Vocabulário e revisões | Reprocessar evidências em ordem determinística, com regra para eventos tardios |
| Preferências de aparelho | Locais |
| Escrita/voz aberta | Pendente, avaliação após sync autorizado |

## Testes obrigatórios
Modo avião antes/durante lição; encerramento de processo antes e após commit; reinício; duplicação e reordenação de eventos; resposta HTTP perdida após commit; duas instalações do mesmo aluno; relógio incorreto; cursor expirado; download interrompido; arquivo corrompido; versão incompatível; armazenamento cheio; revogação; migração Room preservando outbox. Verificar invariantes no banco, não apenas tela. Primeiro marco: baixar → desligar rede → responder → fechar/reabrir → reconectar → confirmar exatamente um efeito no servidor.

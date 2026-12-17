# Tracker de Rastreabilidade

Cada item registrado nos documentos está ligado à sua origem na transcrição (`TRANSCRICAO.md`) ou no código. Para `TRANSCRICAO`, a localização é o timestamp e o falante; para `CODIGO`, o caminho do arquivo.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-CTX-01 | docs/PRD.md | Contexto | Três clientes B2B pediram notificação em tempo real de mudança de status | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-01 | docs/PRD.md | Problema | Clientes consultam GET /orders periodicamente; integração lenta e cara | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-02 | docs/PRD.md | Problema | Atlas pode migrar para concorrente; quer entrega até fim de novembro | TRANSCRICAO | [09:45] Marcos |
| PRD-OBJ-01 | docs/PRD.md | Objetivo / Métrica | Notificação abaixo de 10 segundos é considerada tempo real | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo / Métrica | Prazo de três sprints incluindo revisão de segurança | TRANSCRICAO | [09:47] Larissa |
| PRD-SCOPE-01 | docs/PRD.md | Escopo | Feature apenas outbound | TRANSCRICAO | [09:02] Marcos |
| PRD-OUT-01 | docs/PRD.md | Fora de escopo | Aviso por e-mail adiado para próxima fase | TRANSCRICAO | [09:37] Larissa |
| PRD-OUT-02 | docs/PRD.md | Fora de escopo | Dashboard visual fora; só endpoints | TRANSCRICAO | [09:40] Larissa |
| PRD-OUT-03 | docs/PRD.md | Fora de escopo | Rate limiting de envio: observar e decidir depois | TRANSCRICAO | [09:39] Diego |
| PRD-OUT-04 | docs/PRD.md | Fora de escopo | Arquivamento da outbox após ~30 dias fora do escopo | TRANSCRICAO | [09:08] Diego |
| PRD-OUT-05 | docs/PRD.md | Fora de escopo | Múltiplos workers é problema do futuro | TRANSCRICAO | [09:13] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastro de webhook com url e status; secret gerada e devolvida | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | customer_id no body ou path, não vem do JWT | TRANSCRICAO | [09:32] Larissa |
| PRD-FR-02b | docs/PRD.md | Requisito Funcional | Cadastro pela API autenticado com JWT; há usuários que representam o cliente | TRANSCRICAO | [09:32] Marcos |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | PATCH para editar webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | DELETE para remover webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | GET para listar webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Filtro por lista de status por webhook | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-06b | docs/PRD.md | Requisito Funcional | Filtro aplicado na inserção da outbox | TRANSCRICAO | [09:34] Bruno |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Evento gravado na outbox quando o status muda e enviado por worker | TRANSCRICAO | [09:06] Diego |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Histórico de entregas GET /webhooks/:id/deliveries (últimos 100) | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Replay manual da DLQ por endpoint admin | TRANSCRICAO | [09:18] Diego |
| PRD-FR-09b | docs/PRD.md | Restrição | Replay exige role ADMIN, reaproveitando requireRole | TRANSCRICAO | [09:36] Larissa |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Replay registra quem executou, para auditoria | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Rotação de secret com grace period de 24h | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Headers X-Event-Id, X-Signature, X-Timestamp, Content-Type | TRANSCRICAO | [09:44] Diego |
| PRD-FR-12b | docs/PRD.md | Requisito Funcional | Header X-Webhook-Id | TRANSCRICAO | [09:44] Sofia |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | Formato do payload JSON, sem items | TRANSCRICAO | [09:43] Diego |
| PRD-FR-14 | docs/PRD.md | Requisito Funcional | Backoff exponencial e DLQ após teto de tentativas | TRANSCRICAO | [09:15] Diego |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Cliente lento não pode travar mudança de status | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Atomicidade entre status e evento | TRANSCRICAO | [09:40] Bruno |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | HMAC-SHA256 | TRANSCRICAO | [09:20] Sofia |
| PRD-NFR-04b | docs/PRD.md | Requisito Não Funcional | Secret única por endpoint | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-05 | docs/PRD.md | Restrição | URL https obrigatória, validação Zod | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Limite de 64KB de payload, com erro | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Timeout de 10 segundos no envio | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | At-least-once; duplicatas possíveis | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-09 | docs/PRD.md | Requisito Não Funcional | Worker em processo separado | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-10 | docs/PRD.md | Decisão | Reuso máximo dos padrões existentes | TRANSCRICAO | [09:30] Larissa |
| PRD-NFR-11 | docs/PRD.md | Decisão | Ids UUID, padrão do projeto | TRANSCRICAO | [09:51] Larissa |
| PRD-RISK-01 | docs/PRD.md | Risco | Indisponibilidade de duas horas em manutenção de cliente | TRANSCRICAO | [09:16] Diego |
| PRD-RISK-02 | docs/PRD.md | Risco | Cliente já vazou secret em log | TRANSCRICAO | [09:22] Diego |
| PRD-RISK-03 | docs/PRD.md | Risco | Deduplicação fica com o cliente | TRANSCRICAO | [09:25] Sofia |
| PRD-RISK-03b | docs/PRD.md | Mitigação | Documentar deduplicação no portal de desenvolvedores | TRANSCRICAO | [09:26] Marcos |
| PRD-RISK-04 | docs/PRD.md | Risco | Rollback da mudança de status se o cliente estiver fora do ar, descartado pelo envio assíncrono | TRANSCRICAO | [09:04] Bruno |
| PRD-RISK-05 | docs/PRD.md | Dependência | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-01 | docs/PRD.md | Dependência | Roles ADMIN e OPERATOR existentes | CODIGO | prisma/schema.prisma |
| PRD-TEST-01 | docs/PRD.md | Plano de testes | Testes ponta a ponta previstos na estimativa | TRANSCRICAO | [09:46] Larissa |
| PRD-TEST-02 | docs/PRD.md | Plano de testes | Estrutura de testes existente com Vitest | CODIGO | tests/orders.test.ts |
| RFC-META-01 | docs/RFC.md | Metadado | Larissa abre o doc de design para Bruno e Diego revisarem | TRANSCRICAO | [09:50] Larissa |
| RFC-ALT-01 | docs/RFC.md | Alternativa descartada | Disparo síncrono no service de orders | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa descartada | Redis Streams descartado por infraestrutura extra | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa descartada | Trigger do banco não notifica processo externo | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa descartada | Retry indefinido | TRANSCRICAO | [09:15] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa descartada | 3 tentativas | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-06 | docs/RFC.md | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-07 | docs/RFC.md | Alternativa descartada | Secret global | TRANSCRICAO | [09:21] Sofia |
| RFC-OPEN-01 | docs/RFC.md | Questão em aberto | Rate limiting de envio em aberto | TRANSCRICAO | [09:39] Larissa |
| RFC-OPEN-02 | docs/RFC.md | Questão em aberto | Escala futura com particionamento ou lock | TRANSCRICAO | [09:13] Diego |
| RFC-OPEN-03 | docs/RFC.md | Questão em aberto | E-mail anotado como futuro | TRANSCRICAO | [09:38] Marcos |
| RFC-OPEN-04 | docs/RFC.md | Questão em aberto | Permissões do CRUD podem ser endurecidas depois | TRANSCRICAO | [09:37] Sofia |
| RFC-IMP-01 | docs/RFC.md | Impacto | Integração crítica no changeStatus | TRANSCRICAO | [09:40] Bruno |
| RFC-IMP-02 | docs/RFC.md | Impacto | PrismaClient separado por processo | TRANSCRICAO | [09:30] Bruno |
| RFC-IMP-03 | docs/RFC.md | Impacto | Pool de conexão do Prisma existente | CODIGO | src/config/database.ts |
| FDD-DATA-01 | docs/FDD.md | Decisão | Campos da configuração: url, secret, customer_id, ativo | TRANSCRICAO | [09:21] Bruno |
| FDD-DATA-02 | docs/FDD.md | Decisão | Índices da outbox em status e created_at | TRANSCRICAO | [09:08] Diego |
| FDD-DATA-03 | docs/FDD.md | Decisão | DLQ com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-DATA-04 | docs/FDD.md | Padrão de código | Ids uuid Char(36) nos modelos | CODIGO | prisma/schema.prisma |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | publishWebhookEvent(tx, order, fromStatus, toStatus) | TRANSCRICAO | [09:41] Bruno |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | Função recebe o tx da transação | TRANSCRICAO | [09:41] Diego |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Snapshot do payload na inserção | TRANSCRICAO | [09:52] Larissa |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | event_id UUID gerado na entrada da outbox | TRANSCRICAO | [09:25] Diego |
| FDD-FLUXO-05 | docs/FDD.md | Fluxo | Falha na outbox causa rollback | TRANSCRICAO | [09:41] Diego |
| FDD-FLUXO-06 | docs/FDD.md | Fluxo | Polling a cada 2 segundos | TRANSCRICAO | [09:09] Diego |
| FDD-FLUXO-07 | docs/FDD.md | Fluxo | Single-worker processa em ordem de created_at | TRANSCRICAO | [09:12] Diego |
| FDD-FLUXO-08 | docs/FDD.md | Fluxo | Progressão do backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego |
| FDD-FLUXO-09 | docs/FDD.md | Decisão | 5 tentativas, backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| FDD-FLUXO-10 | docs/FDD.md | Fluxo | Replay recoloca na outbox como pendente | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-11 | docs/FDD.md | Fluxo | Rota de mudança de status PATCH /:id/status | CODIGO | src/modules/orders/order.routes.ts |
| FDD-FLUXO-12 | docs/FDD.md | Fluxo | Máquina de estados do pedido | CODIGO | src/modules/orders/order.status.ts |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | POST de cadastro de webhook | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | Listagem de webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | Histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | Rotação de secret pela API | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | Prefixo /api/v1 da API | CODIGO | src/app.ts |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | Formato de erro com code, message e details | CODIGO | src/middlewares/error.middleware.ts |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | DELETE responde 204 | CODIGO | src/modules/orders/order.controller.ts |
| FDD-ERR-01 | docs/FDD.md | Erro | Códigos WEBHOOK_NOT_FOUND, WEBHOOK_INVALID_URL, WEBHOOK_SECRET_REQUIRED | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-02 | docs/FDD.md | Erro | Prefixo WEBHOOK_ para o módulo | TRANSCRICAO | [09:29] Larissa |
| FDD-ERR-03 | docs/FDD.md | Erro | Validação Zod convertida em ValidationError | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-ERR-04 | docs/FDD.md | Erro | requireRole responde 403 | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-ERR-05 | docs/FDD.md | Erro | Classe base AppError | CODIGO | src/shared/errors/app-error.ts |
| FDD-ERR-06 | docs/FDD.md | Erro | Classes HTTP NotFoundError, ConflictError etc. | CODIGO | src/shared/errors/http-errors.ts |
| FDD-RES-01 | docs/FDD.md | Resiliência | Timeout de 10s tratado como falha e retry | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Resiliência | E-mail como fallback para próxima fase | TRANSCRICAO | [09:48] Larissa |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Logger Pino existente, nada novo | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Redação de campos sensíveis no Pino | CODIGO | src/shared/logger/index.ts |
| FDD-OBS-03 | docs/FDD.md | Observabilidade | requestId por requisição | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-INT-01 | docs/FDD.md | Integração | changeStatus transacional a estender | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração | Registro dos módulos no roteador da API | CODIGO | src/routes/index.ts |
| FDD-INT-03 | docs/FDD.md | Integração | Entry-point da API, referência para src/worker.ts | TRANSCRICAO | [09:11] Larissa |
| FDD-INT-04 | docs/FDD.md | Integração | Worker no mesmo banco e stack, processo diferente | TRANSCRICAO | [09:11] Diego |
| FDD-INT-05 | docs/FDD.md | Integração | Entry-point existente src/server.ts | CODIGO | src/server.ts |
| FDD-INT-06 | docs/FDD.md | Integração | Composição dos módulos | CODIGO | src/app.ts |
| FDD-INT-07 | docs/FDD.md | Integração | Estrutura modular controller/service/repository/routes/schemas | TRANSCRICAO | [09:27] Bruno |
| FDD-INT-08 | docs/FDD.md | Integração | Lógica do worker dentro do módulo | TRANSCRICAO | [09:28] Bruno |
| FDD-INT-09 | docs/FDD.md | Integração | Rota existente protegida por requireRole ADMIN | CODIGO | src/modules/users/user.routes.ts |
| FDD-INT-10 | docs/FDD.md | Integração | Exports das classes de erro | CODIGO | src/shared/errors/index.ts |
| FDD-INT-11 | docs/FDD.md | Integração | Scripts npm do projeto | CODIGO | package.json |
| FDD-ACEITE-01 | docs/FDD.md | Critério de aceite | Decisão at-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| FDD-RISCO-01 | docs/FDD.md | Limitação | Ordenação só por order_id e com single-worker | TRANSCRICAO | [09:13] Larissa |
| FDD-RISCO-02 | docs/FDD.md | Limitação | Clientes não pediram ordenação global | TRANSCRICAO | [09:14] Marcos |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Outbox em MySQL decidido | TRANSCRICAO | [09:08] Larissa |
| ADR-001-CTX | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Proposta do padrão outbox | TRANSCRICAO | [09:06] Diego |
| ADR-001-ALT | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa descartada | Redis Streams sugerido e descartado | TRANSCRICAO | [09:07] Larissa |
| ADR-001-SNAP | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Snapshot na inserção | TRANSCRICAO | [09:52] Diego |
| ADR-001-CODE | docs/adrs/ADR-001-outbox-no-mysql.md | Integração | Transação de changeStatus existente | CODIGO | src/modules/orders/order.service.ts |
| ADR-002 | docs/adrs/ADR-002-retry-com-backoff-e-dlq.md | Decisão | Retry 5 tentativas com backoff | TRANSCRICAO | [09:17] Larissa |
| ADR-002-ALT | docs/adrs/ADR-002-retry-com-backoff-e-dlq.md | Alternativa descartada | Proposta de 3 tentativas | TRANSCRICAO | [09:16] Bruno |
| ADR-002-ALT2 | docs/adrs/ADR-002-retry-com-backoff-e-dlq.md | Alternativa descartada | DLQ como failed na própria outbox, levantada | TRANSCRICAO | [09:17] Larissa |
| ADR-002-AUTH | docs/adrs/ADR-002-retry-com-backoff-e-dlq.md | Restrição | ADMIN obrigatório no replay | TRANSCRICAO | [09:36] Sofia |
| ADR-003 | docs/adrs/ADR-003-hmac-sha256-e-secret-por-endpoint.md | Decisão | HMAC-SHA256, secret por endpoint, rotação 24h | TRANSCRICAO | [09:22] Sofia |
| ADR-003-CTX | docs/adrs/ADR-003-hmac-sha256-e-secret-por-endpoint.md | Contexto | Cliente precisa validar origem e integridade | TRANSCRICAO | [09:19] Sofia |
| ADR-003-SIG | docs/adrs/ADR-003-hmac-sha256-e-secret-por-endpoint.md | Decisão | Assinatura no header X-Signature | TRANSCRICAO | [09:20] Sofia |
| ADR-003-OUT | docs/adrs/ADR-003-hmac-sha256-e-secret-por-endpoint.md | Escopo | Outbound webhook | TRANSCRICAO | [09:03] Sofia |
| ADR-004 | docs/adrs/ADR-004-at-least-once-com-x-event-id.md | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| ADR-005 | docs/adrs/ADR-005-worker-em-processo-separado-com-polling.md | Decisão | Worker em polling de 2s | TRANSCRICAO | [09:10] Larissa |
| ADR-005-OK | docs/adrs/ADR-005-worker-em-processo-separado-com-polling.md | Decisão | 2 segundos atende o negócio | TRANSCRICAO | [09:10] Marcos |
| ADR-005-ALT | docs/adrs/ADR-005-worker-em-processo-separado-com-polling.md | Alternativa descartada | Trigger proposta por Bruno | TRANSCRICAO | [09:09] Bruno |
| ADR-005-DB | docs/adrs/ADR-005-worker-em-processo-separado-com-polling.md | Integração | Mesmo banco, PrismaClient por processo | TRANSCRICAO | [09:11] Bruno |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Decisão | Reuso máximo do que já existe | TRANSCRICAO | [09:30] Larissa |
| ADR-006-CODE1 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Padrão de código | Classes de erro com códigos | CODIGO | src/shared/errors/http-errors.ts |
| ADR-006-CODE2 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Padrão de código | Error middleware centralizado | CODIGO | src/middlewares/error.middleware.ts |

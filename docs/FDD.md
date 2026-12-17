# FDD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Feature** | Webhooks outbound de notificação de mudança de status de pedidos |
| **Documentos relacionados** | [PRD](./PRD.md), [RFC](./RFC.md), [ADRs](./adrs/) |
| **Fonte das decisões** | [TRANSCRICAO.md](../TRANSCRICAO.md) e código da aplicação |

## 1. Contexto e motivação técnica

Clientes B2B precisam ser avisados quando o status dos pedidos deles muda, em menos de 10 segundos ([09:00] Marcos, [09:02] Marcos). Hoje a única forma é consultar `GET /api/v1/orders` periodicamente. A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de `this.prisma.$transaction`, que atualiza `orders`, insere em `order_status_history` e ajusta o estoque dos produtos. A reunião decidiu não fazer chamadas HTTP dentro dessa transação ([09:04] Bruno) e usar uma outbox no MySQL lida por um worker separado ([09:06] Diego, [09:11] Diego).

## 2. Objetivos técnicos

- Registrar o evento de mudança de status de forma atômica com a própria mudança ([09:06] Diego, [09:40] Bruno).
- Entregar o evento ao cliente em menos de 10 segundos no caminho feliz ([09:02] Marcos, [09:09] Diego).
- Não perder eventos quando o cliente está indisponível: retries com backoff e DLQ ([09:15] Diego, [09:18] Diego).
- Permitir que o cliente valide origem e integridade da entrega ([09:19] Sofia).
- Reaproveitar módulos, erros, logger, middlewares e schemas existentes ([09:30] Larissa).

## 3. Escopo e exclusões

**No escopo:** outbox, worker, retry, DLQ e replay ADMIN, CRUD de webhooks, filtro por status, rotação de secret, histórico de entregas, assinatura HMAC, integração com `changeStatus`.

**Exclusões:**
- Webhooks inbound: a feature é só outbound ([09:02] Marcos, [09:03] Sofia).
- Arquivamento de linhas entregues da outbox após cerca de 30 dias ([09:08] Diego).
- Aviso por e-mail quando o webhook falha ([09:37] Larissa).
- Rate limiting de envio ([09:39] Diego).
- Dashboard/painel visual ([09:39] Marcos, [09:40] Larissa).
- Múltiplos workers em paralelo ([09:13] Diego).

## 4. Modelo de dados proposto

Os nomes de tabelas `webhook_outbox` e `webhook_dead_letter` vêm da reunião ([09:06] Diego, [09:18] Diego). Os nomes das tabelas de configuração e de histórico de entregas são proposta deste FDD, seguindo o padrão `@@map` em snake_case de `prisma/schema.prisma`. Todos os ids são UUID ([09:51] Larissa).

| Tabela | Campos principais | Origem |
| --- | --- | --- |
| `webhooks` (configuração) | `id`, `customer_id`, `url`, `secret`, `previous_secret`, `previous_secret_expires_at`, lista de status inscritos, `active`, `created_at`, `updated_at` | url + secret + customer_id + estado ativo ([09:21] Bruno); rotação com grace de 24h ([09:21] Sofia); filtro de status ([09:33] Marcos) |
| `webhook_outbox` | `id`, `webhook_id`, `event_id`, `order_id`, `payload` (snapshot), `status` (pendente, processando, falhou, entregue), `attempts`, `next_attempt_at`, `created_at` | [09:06] Diego, [09:08] Diego, [09:25] Diego, [09:52] Larissa |
| `webhook_dead_letter` | `id`, dados do evento, `payload`, motivo da falha, timestamp | [09:18] Diego |
| `webhook_deliveries` (histórico) | `id`, `webhook_id`, `event_id`, sucesso/falha, `payload`, resposta, tempo de resposta, `attempt`, `created_at` | [09:34] Marcos |

Índices: em `webhook_outbox`, índice no campo de status e em `created_at` ([09:08] Diego).

Observação: a reunião não definiu se cada linha da outbox representa um evento ou um evento por webhook inscrito. Como a assinatura e a URL são por endpoint, este FDD propõe **uma linha por webhook inscrito**, cada uma referenciando seu `webhook_id`, com o mesmo `event_id` por mudança de status. Validar na revisão.

## 5. Fluxos detalhados

### 5.1 Criação do evento na outbox

1. Um usuário autenticado chama `PATCH /api/v1/orders/:id/status` (`src/modules/orders/order.routes.ts`), que chega a `OrderService.changeStatus`.
2. Dentro da transação, o service valida a transição com `canTransition` (`src/modules/orders/order.status.ts`), ajusta estoque quando aplicável, atualiza o pedido e grava o histórico.
3. Antes do fim da transação, chama `publishWebhookEvent(tx, order, fromStatus, toStatus)` ([09:41] Bruno).
4. `publishWebhookEvent` busca os webhooks **ativos** do `customerId` do pedido que incluem `toStatus` na lista de status inscritos ([09:33] Marcos).
5. Se nenhum webhook quer aquele status, nada é inserido ([09:34] Bruno).
6. Caso contrário, renderiza o payload (snapshot do estado no momento da mudança) ([09:52] Larissa), gera o `event_id` UUID ([09:25] Diego) e insere as linhas em `webhook_outbox` com status pendente, usando o `tx` recebido.
7. Se a inserção falhar, a transação inteira faz rollback: não pode haver status alterado sem evento registrado ([09:40] Bruno, [09:41] Diego).
8. Se o payload passar de 64KB, é erro ([09:24] Larissa). Como isso ocorreria dentro da transação de status, este FDD propõe validar o tamanho na inserção e tratar a falha como rollback; confirmar na revisão.

### 5.2 Processamento pelo worker

1. `src/worker.ts` inicia, cria sua própria instância de `PrismaClient` ([09:30] Bruno) e entra em loop.
2. A cada 2 segundos, busca os eventos pendentes mais antigos, em batch pequeno, ordenados por `created_at` ([09:08] Diego, [09:09] Diego). Também busca eventos em falha cujo `next_attempt_at` já passou.
3. Marca os eventos selecionados como processando.
4. Para cada evento, monta os headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json` ([09:44] Diego, [09:44] Sofia) e faz `POST` na URL do webhook com timeout de 10 segundos ([09:42] Diego).
5. Resposta 2xx: marca como entregue e registra a entrega no histórico.
6. Erro de rede, timeout ou resposta não 2xx: registra a tentativa no histórico e aplica a política de retry (5.3). Respostas 2xx como sucesso é a convenção usual de HTTP; a reunião não definiu quais códigos contam como sucesso.
7. Single-worker: processa em ordem de `created_at`, preservando a ordem por `order_id` ([09:12] Diego).

### 5.3 Retry

- Após a falha da tentativa *n*, agenda a próxima para daqui a: 1 min (após a 1ª falha), 5 min, 30 min, 2 h e 12 h ([09:17] Diego).
- Total de 5 tentativas; quase 15 horas entre a primeira falha e a última tentativa ([09:17] Diego).
- Cada reenvio usa o mesmo `event_id`, então o cliente pode deduplicar ([09:25] Diego).

Interpretação a validar: a reunião fixou "5 tentativas" e a progressão "1m/5m/30m/2h/12h", mas não disse se a primeira tentativa (a entrega original) conta entre as 5. Este FDD assume 1 entrega original + até 5 retries nos intervalos acima; se a entrega original contar, são 4 retries. Confirmar com Diego na revisão.

### 5.4 DLQ e replay

1. Esgotadas as tentativas, o evento é considerado falha permanente e movido para `webhook_dead_letter`, com payload, motivo da falha e timestamp ([09:15] Diego, [09:18] Diego).
2. Um ADMIN chama `POST /api/v1/admin/webhooks/dead-letter/:id/replay` ([09:18] Diego).
3. A rota exige `authenticate` e `requireRole('ADMIN')` ([09:36] Larissa).
4. O replay registra em log quem o executou, para auditoria ([09:36] Sofia).
5. O evento volta para a outbox como pendente ([09:18] Diego).

## 6. Contratos públicos

Prefixo `/api/v1`, conforme `src/app.ts`. Todas as rotas exigem `Authorization: Bearer <JWT>` (`authenticate`). Os caminhos do CRUD não foram fixados na reunião; a reunião disse apenas que o `customer_id` vai "no body ou no path" ([09:32] Larissa) e citou `GET /webhooks/:id/deliveries` ([09:34] Marcos) e `POST /admin/webhooks/dead-letter/:id/replay` ([09:35] Diego). Os caminhos abaixo são proposta deste FDD. Erros seguem o formato `{ "error": { "code", "message", "details" } }` de `src/middlewares/error.middleware.ts`.

### 6.1 POST /api/v1/webhooks — cadastrar webhook

Origem: [09:31] Marcos. A secret é gerada pela plataforma e devolvida na criação. Qualquer role autenticada ([09:37] Sofia).

Request:
```http
POST /api/v1/webhooks
Authorization: Bearer <jwt>
Content-Type: application/json

{
  "customerId": "0b8f3c2e-6d4a-4f1e-9a7b-2c5d8e1f4a60",
  "url": "https://integracao.atlascomercial.example/webhooks/pedidos",
  "statuses": ["SHIPPED", "DELIVERED"]
}
```

Response `201 Created`:
```json
{
  "id": "7d1c9a52-3e8b-4c0f-a6d2-9b4e7f1c2a83",
  "customerId": "0b8f3c2e-6d4a-4f1e-9a7b-2c5d8e1f4a60",
  "url": "https://integracao.atlascomercial.example/webhooks/pedidos",
  "statuses": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "<secret gerada, exibida apenas na criação>",
  "createdAt": "2026-11-10T12:00:00.000Z"
}
```

Erros: `400 VALIDATION_ERROR` (corpo inválido ou URL não `https`), `401 UNAUTHORIZED`, `404 NOT_FOUND` (cliente inexistente).

### 6.2 GET /api/v1/webhooks?customerId=... — listar webhooks de um cliente

Origem: [09:33] Bruno.

Request:
```http
GET /api/v1/webhooks?customerId=0b8f3c2e-6d4a-4f1e-9a7b-2c5d8e1f4a60
Authorization: Bearer <jwt>
```

Response `200 OK`:
```json
{
  "data": [
    {
      "id": "7d1c9a52-3e8b-4c0f-a6d2-9b4e7f1c2a83",
      "customerId": "0b8f3c2e-6d4a-4f1e-9a7b-2c5d8e1f4a60",
      "url": "https://integracao.atlascomercial.example/webhooks/pedidos",
      "statuses": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-11-10T12:00:00.000Z"
    }
  ]
}
```

A secret não é devolvida na listagem (proposta de segurança deste FDD). Erros: `400 VALIDATION_ERROR`, `401 UNAUTHORIZED`.

### 6.3 PATCH /api/v1/webhooks/:id — editar webhook

Origem: [09:33] Bruno.

Request:
```http
PATCH /api/v1/webhooks/7d1c9a52-3e8b-4c0f-a6d2-9b4e7f1c2a83
Authorization: Bearer <jwt>
Content-Type: application/json

{
  "url": "https://integracao.atlascomercial.example/v2/webhooks",
  "statuses": ["PAID", "SHIPPED", "DELIVERED"],
  "active": false
}
```

Response `200 OK`: o webhook atualizado, sem a secret.
```json
{
  "id": "7d1c9a52-3e8b-4c0f-a6d2-9b4e7f1c2a83",
  "customerId": "0b8f3c2e-6d4a-4f1e-9a7b-2c5d8e1f4a60",
  "url": "https://integracao.atlascomercial.example/v2/webhooks",
  "statuses": ["PAID", "SHIPPED", "DELIVERED"],
  "active": false,
  "updatedAt": "2026-11-11T09:30:00.000Z"
}
```

Erros: `400 VALIDATION_ERROR`, `401 UNAUTHORIZED`, `404 WEBHOOK_NOT_FOUND`.

### 6.4 DELETE /api/v1/webhooks/:id — remover webhook

Origem: [09:33] Bruno.

Request:
```http
DELETE /api/v1/webhooks/7d1c9a52-3e8b-4c0f-a6d2-9b4e7f1c2a83
Authorization: Bearer <jwt>
```

Response: `204 No Content`, sem corpo, como os demais `DELETE` da API (`src/modules/orders/order.controller.ts`).

Erros: `401 UNAUTHORIZED`, `404 WEBHOOK_NOT_FOUND`.

### 6.5 POST /api/v1/webhooks/:id/rotate-secret — rotacionar a secret

Origem: "Endpoint pro cliente conseguir pedir nova secret pela API" ([09:21] Sofia). O caminho é proposta deste FDD.

Request:
```http
POST /api/v1/webhooks/7d1c9a52-3e8b-4c0f-a6d2-9b4e7f1c2a83/rotate-secret
Authorization: Bearer <jwt>
```

Response `200 OK`:
```json
{
  "id": "7d1c9a52-3e8b-4c0f-a6d2-9b4e7f1c2a83",
  "secret": "<nova secret>",
  "previousSecretExpiresAt": "2026-11-12T09:30:00.000Z"
}
```

A secret anterior continua válida por 24 horas ([09:21] Sofia). Como o worker assina as entregas, durante o grace period ele pode assinar com a secret atual; a anterior serve para o cliente que ainda não migrou validar. Erros: `401 UNAUTHORIZED`, `404 WEBHOOK_NOT_FOUND`.

### 6.6 GET /api/v1/webhooks/:id/deliveries — histórico de entregas

Origem: [09:34] Marcos, "últimos 100 webhooks que vocês mandaram pra mim, sucesso/falha, payload, response, tempo de resposta".

Request:
```http
GET /api/v1/webhooks/7d1c9a52-3e8b-4c0f-a6d2-9b4e7f1c2a83/deliveries
Authorization: Bearer <jwt>
```

Response `200 OK`:
```json
{
  "data": [
    {
      "id": "c3a1f0e2-5b7d-4e9a-8c6f-1d2e3f4a5b6c",
      "eventId": "9f8e7d6c-5b4a-4392-8170-6f5e4d3c2b1a",
      "attempt": 1,
      "success": true,
      "responseStatus": 200,
      "durationMs": 184,
      "payload": {
        "event_id": "9f8e7d6c-5b4a-4392-8170-6f5e4d3c2b1a",
        "event_type": "order.status_changed",
        "to_status": "SHIPPED"
      },
      "createdAt": "2026-11-10T12:05:02.000Z"
    }
  ]
}
```

Erros: `401 UNAUTHORIZED`, `404 WEBHOOK_NOT_FOUND`.

### 6.7 POST /api/v1/admin/webhooks/dead-letter/:id/replay — reprocessar item da DLQ

Origem: [09:18] Diego, [09:35] Diego. Exige role ADMIN ([09:36] Sofia).

Request:
```http
POST /api/v1/admin/webhooks/dead-letter/5a4b3c2d-1e0f-4a9b-8c7d-6e5f4a3b2c1d/replay
Authorization: Bearer <jwt-admin>
```

Response `200 OK` (proposta: devolver o evento recolocado como pendente):
```json
{
  "deadLetterId": "5a4b3c2d-1e0f-4a9b-8c7d-6e5f4a3b2c1d",
  "outboxId": "2b3c4d5e-6f70-4819-a2b3-c4d5e6f70819",
  "status": "pendente"
}
```

Erros: `401 UNAUTHORIZED`, `403 FORBIDDEN` (role diferente de ADMIN), `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`.

### 6.8 Entrega ao cliente (saída do worker)

```http
POST https://integracao.atlascomercial.example/webhooks/pedidos
Content-Type: application/json
X-Event-Id: 9f8e7d6c-5b4a-4392-8170-6f5e4d3c2b1a
X-Webhook-Id: 7d1c9a52-3e8b-4c0f-a6d2-9b4e7f1c2a83
X-Signature: <HMAC-SHA256 do corpo>
X-Timestamp: 2026-11-10T12:05:02.000Z

{
  "event_id": "9f8e7d6c-5b4a-4392-8170-6f5e4d3c2b1a",
  "event_type": "order.status_changed",
  "timestamp": "2026-11-10T12:05:00.000Z",
  "order_id": "1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "0b8f3c2e-6d4a-4f1e-9a7b-2c5d8e1f4a60",
  "total_cents": 15990
}
```

Campos do payload conforme [09:43] Diego; sem `items`. Headers conforme [09:44] Diego e [09:44] Sofia. O cliente responde 2xx para confirmar e deduplica por `X-Event-Id` ([09:25] Diego).

## 7. Matriz de erros previstos

Os códigos do módulo usam o prefixo `WEBHOOK_` ([09:28] Bruno, [09:29] Larissa). Os códigos genéricos existentes (`VALIDATION_ERROR`, `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`) continuam vindo dos middlewares e classes atuais. Os nomes específicos abaixo, exceto os três citados por Bruno, são proposta deste FDD.

| Código | HTTP | Quando ocorre | Origem |
| --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | Webhook inexistente em GET deliveries, PATCH, DELETE ou rotação | [09:28] Bruno |
| `WEBHOOK_INVALID_URL` | 400 | URL que não é `https` ou malformada | [09:28] Bruno, [09:23] Sofia |
| `WEBHOOK_SECRET_REQUIRED` | 400 | Operação que exige secret sem secret disponível | [09:28] Bruno |
| `WEBHOOK_INVALID_STATUS` | 400 | Status fora do enum `OrderStatus` na lista de inscrição | [09:33] Marcos; enum em `prisma/schema.prisma` |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Replay de item inexistente na DLQ | [09:18] Diego |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | Payload do evento acima de 64KB | [09:24] Larissa |
| `VALIDATION_ERROR` | 400 | Corpo, query ou params inválidos no schema Zod | `src/middlewares/validate.middleware.ts` |
| `UNAUTHORIZED` | 401 | JWT ausente ou inválido | `src/middlewares/auth.middleware.ts` |
| `FORBIDDEN` | 403 | Replay chamado por usuário sem role ADMIN | `requireRole` em `src/middlewares/auth.middleware.ts` |
| `NOT_FOUND` | 404 | `customerId` inexistente no cadastro | `NotFoundError` em `src/shared/errors/http-errors.ts` |

## 8. Estratégias de resiliência

- **Timeout:** 10 segundos por chamada HTTP; sem resposta nesse prazo, falha e retry ([09:42] Diego).
- **Retries e backoff:** 5 tentativas, 1m/5m/30m/2h/12h ([09:17] Larissa).
- **Fallback:** DLQ persistida em tabela separada e replay manual por ADMIN ([09:18] Diego). E-mail como fallback fica para a próxima fase ([09:48] Larissa).
- **Atomicidade:** evento gravado na mesma transação da mudança de status; falha na outbox gera rollback ([09:40] Bruno).
- **Isolamento de processo:** worker separado da API ([09:11] Diego).
- **Duplicatas:** at-least-once com `X-Event-Id` ([09:26] Larissa).
- **Limite de payload:** 64KB, com erro se ultrapassar ([09:24] Larissa).

## 9. Observabilidade

A reunião não detalhou observabilidade; o que segue reaproveita o que existe no código e é proposta deste FDD, a validar na revisão.

- **Logs:** usar o logger Pino existente (`src/shared/logger/index.ts`), sem biblioteca nova ([09:29] Bruno). Registrar eventos estruturados como `webhook_enqueued`, `webhook_delivery_succeeded`, `webhook_delivery_failed`, `webhook_moved_to_dead_letter` e `webhook_dead_letter_replayed`, sempre com `eventId`, `webhookId` e `attempt`. O replay registra o usuário ADMIN que o executou ([09:36] Sofia). Nunca registrar a secret. O Pino já tem `redact`, mas a lista atual (`src/shared/logger/index.ts`) cobre `authorization`, `cookie`, `password`, `passwordHash`, `token` e `accessToken`, e não `secret`. O logger é criado uma vez na importação do módulo e o worker roda em outro processo; então, em vez de alterar essa lista, o worker e o módulo não devem passar a secret aos logs (omitir o campo nos objetos logados).
- **Métricas:** propostas — eventos pendentes na outbox, idade do evento pendente mais antigo, entregas por resultado (sucesso/falha), tentativas de retry, itens na DLQ e duração das chamadas HTTP. Servem para acompanhar a meta de menos de 10 segundos ([09:02] Marcos) e para decidir sobre rate limiting, que ficou como "observar" ([09:39] Diego).
- **Tracing:** usar o `event_id` como identificador de correlação ponta a ponta (inserção na outbox, tentativas, DLQ, replay), e o `requestId` já gerado por `src/middlewares/request-logger.middleware.ts` para correlacionar a requisição `PATCH /orders/:id/status` que originou o evento. Não há biblioteca de tracing no `package.json` atual.

## 10. Integração com o sistema existente

| Arquivo | Como o módulo de webhooks se integra |
| --- | --- |
| `src/modules/orders/order.service.ts` | Em `changeStatus`, depois de `tx.orderStatusHistory.create` e antes de retornar, chamar `publishWebhookEvent(tx, order, from, to)` passando o `tx` da transação ([09:41] Bruno). Se a função lançar erro, a transação faz rollback ([09:40] Bruno). |
| `src/modules/orders/order.status.ts` | Os status e transições válidas (`canTransition`) definem quais mudanças chegam à outbox; a lista de status aceita no filtro do webhook usa o enum `OrderStatus`. |
| `prisma/schema.prisma` | Adicionar os modelos das tabelas de webhook, com id `String @id @default(uuid()) @db.Char(36)`, como os modelos atuais, e relação com `Customer` por `customerId`. |
| `src/app.ts` | Registrar o controller de webhooks em `buildControllers`, como os demais módulos. |
| `src/routes/index.ts` | Acrescentar `webhooks` e as rotas admin ao tipo `Controllers` e montar `router.use('/webhooks', ...)` e `router.use('/admin/webhooks', ...)`. |
| `src/server.ts` | Referência para a nova entry-point `src/worker.ts`, com bootstrap e shutdown gracioso (`prisma.$disconnect()`) equivalentes ([09:11] Larissa). |
| `src/config/database.ts` | O worker cria sua própria instância com `createPrismaClient()`, pois o `PrismaClient` é por processo ([09:30] Bruno). |
| `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts` | Criar erros do módulo derivados de `AppError` ou das classes HTTP existentes, com códigos `WEBHOOK_*` ([09:28] Bruno). |
| `src/middlewares/error.middleware.ts` | Trata `AppError`, `ZodError` e erros do Prisma sem alterações ([09:29] Bruno). |
| `src/middlewares/auth.middleware.ts` | `authenticate` em todas as rotas de webhook; `requireRole('ADMIN')` no replay ([09:36] Larissa). |
| `src/middlewares/validate.middleware.ts` | Validar body, query e params com schemas Zod, incluindo a exigência de `https` ([09:23] Sofia). |
| `src/shared/logger/index.ts` | Logs do módulo e do worker com o Pino existente ([09:29] Bruno). |
| `src/modules/users/user.routes.ts` | Exemplo existente de rota protegida com `authenticate` + `requireRole('ADMIN')`, a seguir no replay. |
| `package.json` | Adicionar o script `npm run worker` ([09:11] Larissa). `crypto` nativo do Node atende HMAC-SHA256, sem dependência nova. |

Estrutura proposta do módulo ([09:27] Bruno, [09:28] Bruno): `src/modules/webhooks/webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.routes.ts`, `webhook.schemas.ts`, `webhook.worker.ts` (ou `webhook.processor.ts`), `webhook.publisher.ts` (a função `publishWebhookEvent`) e `webhook.signature.ts`.

## 11. Dependências e compatibilidade

- MySQL e Prisma já existentes; nenhuma infraestrutura nova ([09:07] Diego).
- Node.js >= 20 (`package.json`), com `fetch` nativo para as chamadas HTTP do worker (proposta).
- A API de pedidos não muda de contrato; apenas `changeStatus` ganha a gravação na outbox.
- Clientes precisam de endpoint `https`, verificação de HMAC-SHA256 e deduplicação por `X-Event-Id` ([09:23] Sofia, [09:25] Diego).

## 12. Critérios de aceite técnicos

- Uma mudança de status de pedido cujo cliente tem webhook ativo inscrito naquele status gera linha na outbox na mesma transação; se a inserção na outbox falhar, o status não muda.
- Mudança para status em que nenhum webhook do cliente está inscrito não gera linha na outbox ([09:34] Bruno).
- O evento entregue reflete o estado do pedido no momento da mudança (snapshot) ([09:52] Larissa).
- No caminho feliz, a entrega ocorre em menos de 10 segundos ([09:02] Marcos).
- Cada entrega leva `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json`, e a assinatura confere com HMAC-SHA256 do corpo ([09:44] Diego, [09:44] Sofia, [09:22] Sofia).
- Falhas seguem 1m/5m/30m/2h/12h e, após esgotar as tentativas, o evento vai para `webhook_dead_letter` ([09:17] Larissa, [09:18] Diego).
- Chamada sem resposta em 10 segundos conta como falha ([09:42] Diego).
- Replay da DLQ só funciona com role ADMIN, registra quem executou e recoloca o evento como pendente ([09:36] Sofia, [09:18] Diego).
- Cadastro com URL `http` é recusado ([09:23] Sofia).
- Após rotação, a secret anterior vale por 24 horas ([09:21] Sofia).
- Reiniciar a API não interrompe o worker ([09:11] Diego).

## 13. Riscos e mitigação

| Risco | Mitigação |
| --- | --- |
| Inserção na outbox aumentar a duração da transação de `changeStatus` | Apenas leitura dos webhooks do cliente e inserção; nenhuma chamada externa dentro da transação ([09:04] Bruno). |
| Crescimento da outbox degradar o polling | Índices em status e `created_at`, leitura em batch pequeno ([09:08] Diego); arquivamento futuro fora do escopo. |
| Worker cair e eventos ficarem em "processando" | Não discutido na reunião; definir na revisão como recuperar eventos presos em processando. |
| Secret vazada pelo cliente | Secret por endpoint e rotação com grace de 24h ([09:21] Sofia). |
| Cliente não tratar duplicatas | Documentação destacada no portal de desenvolvedores ([09:26] Marcos). |
| Ambiguidade sobre a contagem das 5 tentativas | Confirmar com Diego antes da implementação (seção 5.3). |

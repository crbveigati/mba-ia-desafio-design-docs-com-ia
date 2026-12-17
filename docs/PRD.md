# PRD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| **Feature** | Webhooks outbound de notificação de mudança de status de pedidos |
| **Documentos relacionados** | [RFC](./RFC.md) (proposta técnica), [FDD](./FDD.md) (implementação), [ADRs](./adrs/), [Tracker](./TRACKER.md) |
| **Fonte** | Reunião técnica registrada em [TRANSCRICAO.md](../TRANSCRICAO.md) |

## 1. Resumo e contexto

Clientes B2B querem ser notificados quando o status dos pedidos deles muda na plataforma. A feature entrega **webhooks de saída**: a plataforma chama um endpoint cadastrado pelo cliente a cada mudança de status relevante, sem que o cliente precise consultar a API repetidamente ([09:00] Marcos, [09:02] Marcos). As decisões técnicas foram tomadas em reunião entre tech lead, PM, engenharia e segurança.

## 2. Problema e motivação

- Na semana anterior à reunião, três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) fizeram um pedido formal de notificação em tempo real das mudanças de status ([09:00] Marcos).
- Hoje eles consultam `GET /orders` de tempos em tempos, o que deixa a integração lenta e cara para eles ([09:00] Marcos).
- A Atlas sugeriu que pode migrar para um concorrente se a entrega não acontecer até o fim do trimestre, e quer a entrega para o fim de novembro ([09:00] Marcos, [09:45] Marcos).

## 3. Público-alvo e cenários de uso

**Público:** clientes B2B que integram seus sistemas com a API do OMS, representados por usuários do nosso sistema autenticados por JWT ([09:32] Marcos).

**Cenários:**
1. O cliente cadastra um webhook informando a URL e os status que quer receber, por exemplo só `SHIPPED` e `DELIVERED`, e recebe a secret gerada pela plataforma ([09:31] Marcos, [09:33] Marcos).
2. Um pedido do cliente muda de status e o endpoint do cliente recebe um `POST` assinado com os dados da mudança ([09:06] Diego, [09:20] Sofia).
3. O endpoint do cliente está fora do ar; a plataforma tenta de novo ao longo de quase 15 horas e, se continuar falhando, guarda o evento na DLQ ([09:17] Diego, [09:18] Diego).
4. O cliente consulta o histórico das últimas entregas para diagnosticar problemas ([09:34] Marcos).
5. O cliente rotaciona a secret, por exemplo após um vazamento, e tem 24 horas para migrar ([09:21] Sofia, [09:22] Diego).
6. Um ADMIN reprocessa manualmente um evento da DLQ ([09:18] Diego, [09:36] Sofia).

## 4. Objetivos e métricas de sucesso

| Objetivo | Métrica | Meta |
| --- | --- | --- |
| Notificação percebida como tempo real | Tempo entre a mudança de status e a entrega ao cliente, no caminho feliz | **Abaixo de 10 segundos** ([09:02] Marcos); o polling de 2 segundos foi aceito por atender isso ([09:09] Diego, [09:10] Marcos) |
| Reter os clientes B2B solicitantes | Entrega da feature no prazo | Fim de novembro, prazo pedido pela Atlas; três sprints estimadas ([09:45] Marcos, [09:47] Larissa) |
| Não perder eventos em indisponibilidades do cliente | Janela de retentativas antes da DLQ | **5 tentativas**, cobrindo quase 15 horas ([09:17] Diego, [09:17] Marcos) |

## 5. Escopo

### Incluso
- Cadastro, edição, remoção e listagem de webhooks por cliente ([09:31] Marcos, [09:33] Bruno).
- Filtro dos status que cada webhook quer receber ([09:33] Marcos).
- Envio outbound assinado quando o status muda ([09:02] Marcos, [09:20] Sofia).
- Retries com backoff e DLQ, com replay administrativo ([09:17] Larissa, [09:18] Diego).
- Rotação de secret ([09:21] Sofia).
- Histórico de entregas ([09:34] Marcos).

### Fora de escopo
- **Aviso por e-mail ao cliente quando o webhook falha**: "Email tá fora de escopo dessa fase. Talvez próxima fase" ([09:37] Larissa).
- **Dashboard visual / painel para o cliente ver os webhooks**: "Não, agora não. Só endpoints" ([09:40] Larissa).
- **Rate limiting de envio para o cliente**: fora do escopo por enquanto; observar e decidir depois ([09:39] Diego, [09:39] Larissa).
- **Webhooks de entrada (inbound)**: os clientes querem receber, não mandar ([09:02] Marcos).
- **Arquivamento das linhas entregues da outbox** após cerca de 30 dias ([09:08] Diego).
- **Escala com múltiplos workers** e particionamento por `order_id` ([09:13] Diego).
- **Garantia exactly-once** e ordenação global ([09:25] Diego, [09:13] Larissa).

## 6. Requisitos funcionais

| ID | Requisito | Origem |
| --- | --- | --- |
| PRD-FR-01 | O cliente pode cadastrar um webhook por `POST`, informando a URL e a lista de status que quer receber; a secret é gerada pela plataforma e devolvida na criação. | [09:31] Marcos |
| PRD-FR-02 | O `customer_id` do webhook é informado no body ou no path, não vem do JWT; o endpoint é autenticado com o JWT do sistema. | [09:32] Larissa, [09:32] Marcos |
| PRD-FR-03 | O cliente pode editar um webhook (`PATCH`). | [09:33] Bruno |
| PRD-FR-04 | O cliente pode remover um webhook (`DELETE`). | [09:33] Bruno |
| PRD-FR-05 | O cliente pode listar os webhooks de um cliente (`GET`). | [09:33] Bruno |
| PRD-FR-06 | Cada webhook escolhe quais status quer receber; o filtro é aplicado na inserção na outbox, e se nenhum webhook do cliente quer aquele status, nada é inserido. | [09:33] Marcos, [09:34] Bruno |
| PRD-FR-07 | Quando o status de um pedido muda, a plataforma envia o evento aos webhooks inscritos do cliente. | [09:00] Marcos, [09:06] Diego |
| PRD-FR-08 | O cliente pode consultar o histórico de entregas de um webhook (`GET /webhooks/:id/deliveries`): últimos 100 envios, com sucesso/falha, payload, resposta e tempo de resposta. | [09:34] Marcos |
| PRD-FR-09 | Um ADMIN pode reprocessar manualmente um item da DLQ por `POST /admin/webhooks/dead-letter/:id/replay`, que o recoloca na outbox como pendente. | [09:18] Diego, [09:36] Larissa |
| PRD-FR-10 | O replay da DLQ registra quem o executou, para auditoria. | [09:36] Sofia |
| PRD-FR-11 | O cliente pode pedir uma nova secret pela API; a secret antiga continua válida por 24 horas após a rotação. | [09:21] Sofia |
| PRD-FR-12 | Cada entrega leva os headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json`. | [09:44] Diego, [09:44] Sofia |
| PRD-FR-13 | O payload é JSON com `event_id`, `event_type` (`order.status_changed`), timestamp ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos do pedido como `total_cents`, sem os itens. | [09:43] Diego |
| PRD-FR-14 | Entregas que falham são retentadas com backoff; esgotadas as tentativas, o evento vai para a DLQ. | [09:15] Diego |

## 7. Requisitos não funcionais

| ID | Requisito | Origem |
| --- | --- | --- |
| PRD-NFR-01 | Entrega em menos de 10 segundos no caminho feliz. | [09:02] Marcos |
| PRD-NFR-02 | A mudança de status não pode depender da disponibilidade ou velocidade do endpoint do cliente. | [09:04] Bruno |
| PRD-NFR-03 | O evento é registrado atomicamente com a mudança de status. | [09:06] Diego, [09:40] Bruno |
| PRD-NFR-04 | Entregas assinadas com HMAC-SHA256, com secret única por endpoint. | [09:20] Sofia, [09:21] Sofia |
| PRD-NFR-05 | URL do webhook obrigatoriamente `https`. | [09:23] Sofia |
| PRD-NFR-06 | Payload limitado a 64KB; acima disso, erro, sem truncar. | [09:23] Sofia, [09:24] Diego |
| PRD-NFR-07 | Timeout de 10 segundos na chamada HTTP ao cliente. | [09:42] Diego |
| PRD-NFR-08 | Garantia at-least-once; o cliente deduplica por `X-Event-Id`. | [09:24] Diego, [09:25] Diego |
| PRD-NFR-09 | O worker roda em processo separado da API. | [09:11] Diego |
| PRD-NFR-10 | Seguir os padrões existentes: `AppError`, Pino, error middleware, módulos, schemas Zod e códigos de erro com prefixo `WEBHOOK_`. | [09:30] Larissa, [09:29] Larissa |
| PRD-NFR-11 | Identificadores UUID, como no resto do projeto. | [09:51] Larissa |

## 8. Decisões e trade-offs principais

Resumo; o detalhe está nos ADRs e no RFC.

- **Outbox no MySQL** em vez de envio síncrono ou Redis Streams: consistência transacional sem infraestrutura nova ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md)).
- **Retry com 5 tentativas e DLQ separada**: cobre indisponibilidades longas sem deixar eventos pendurados para sempre ([ADR-002](./adrs/ADR-002-retry-com-backoff-e-dlq.md)).
- **HMAC-SHA256 com secret por endpoint**: isola vazamentos; a rotação mantém a secret antiga por 24h ([ADR-003](./adrs/ADR-003-hmac-sha256-e-secret-por-endpoint.md)).
- **At-least-once com `X-Event-Id`**: simples, mas transfere a deduplicação ao cliente ([ADR-004](./adrs/ADR-004-at-least-once-com-x-event-id.md)).
- **Worker separado em polling de 2s**: até 2s de latência extra em troca de simplicidade ([ADR-005](./adrs/ADR-005-worker-em-processo-separado-com-polling.md)).
- **Reuso dos padrões do projeto** ([ADR-006](./adrs/ADR-006-reuso-dos-padroes-existentes.md)).

## 9. Dependências

- Banco MySQL e Prisma existentes; nenhuma infraestrutura nova ([09:07] Diego).
- Transação de mudança de status em `src/modules/orders/order.service.ts` ([09:40] Bruno).
- Autenticação JWT e roles `ADMIN`/`OPERATOR` existentes (`src/middlewares/auth.middleware.ts`, `prisma/schema.prisma`).
- Endpoints `https` dos clientes capazes de validar HMAC e deduplicar eventos ([09:23] Sofia, [09:25] Diego).
- Documentação no portal de desenvolvedores, a cargo do Marcos ([09:26] Marcos, [09:40] Marcos).
- Revisão de segurança da Sofia antes do deploy, com pelo menos dois dias úteis ([09:46] Sofia).

## 10. Riscos e mitigação

| ID | Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- | --- |
| PRD-RISK-01 | Cliente indisponível por mais de ~15 horas perde as notificações, que vão para a DLQ. | Média (já houve cliente com duas horas de manutenção planejada, [09:16] Diego) | Alto | Retries até quase 15 horas, DLQ persistida e replay manual por ADMIN ([09:17] Diego, [09:18] Diego). |
| PRD-RISK-02 | Vazamento da secret do webhook pelo cliente. | Média (já ocorreu em log de aplicação de cliente, [09:22] Diego) | Alto | Secret única por endpoint e rotação com grace period de 24h ([09:21] Sofia). |
| PRD-RISK-03 | Cliente não deduplica eventos repetidos. | Média | Médio | `X-Event-Id` em toda entrega e documentação destacada no portal ([09:25] Diego, [09:26] Marcos). |
| PRD-RISK-04 | Cliente lento ou fora do ar afetar a operação de pedidos. | Média | Alto | Envio assíncrono via outbox e worker, com timeout de 10s ([09:04] Bruno, [09:42] Diego). |
| PRD-RISK-05 | Falha de segurança na assinatura ou na geração de secret. | Baixa | Alto | Revisão de segurança da Sofia antes do deploy ([09:46] Sofia). |

## 11. Critérios de aceitação

- Um cliente autenticado cadastra um webhook `https` com uma lista de status e recebe a secret na resposta.
- Cadastro com URL `http` é recusado com erro de validação ([09:23] Sofia).
- Quando um pedido do cliente muda para um status inscrito, o endpoint recebe um `POST` assinado em menos de 10 segundos, com os headers definidos.
- Mudança para status não inscrito por nenhum webhook do cliente não gera envio ([09:34] Bruno).
- Se o endpoint falha, há novas tentativas em 1m, 5m, 30m, 2h e 12h; depois o evento aparece na DLQ.
- Um ADMIN consegue reprocessar um item da DLQ; um usuário não ADMIN recebe 403.
- O histórico de entregas mostra os últimos envios com sucesso/falha, payload, resposta e tempo de resposta.
- Após rotacionar a secret, a anterior continua válida por 24 horas.

## 12. Estratégia de testes e validação

A reunião não definiu estratégia de testes, mas estimou a integração no `order.service` e testes ponta a ponta em meio sprint ([09:46] Larissa). Proposta, apoiada na estrutura de testes existente (`tests/orders.test.ts`, `tests/helpers/factories.ts`, Vitest e Supertest em `package.json`):

- **Testes de integração da API** para o CRUD de webhooks, deliveries, rotação e replay, incluindo 403 para não ADMIN e recusa de URL `http`.
- **Testes transacionais**: mudança de status gera evento na outbox; falha simulada na inserção da outbox desfaz a mudança de status; status não inscrito não gera evento.
- **Testes do worker**: entrega com sucesso, timeout, retries nos intervalos definidos, ida para a DLQ e replay.
- **Testes de assinatura**: HMAC-SHA256 do corpo confere; secret anterior aceita durante 24h após rotação.
- **Ponta a ponta**: mudar status de um pedido e verificar a recepção em um endpoint de teste em menos de 10 segundos.
- **Revisão de segurança** da Sofia antes do deploy ([09:46] Sofia).

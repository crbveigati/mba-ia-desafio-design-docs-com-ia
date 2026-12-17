# RFC: Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
| --- | --- |
| **Título** | Sistema de Webhooks de Notificação de Pedidos (outbound) |
| **Autor** | Larissa (Tech Lead), responsável por abrir o documento de design da feature ([09:50] Larissa) |
| **Status** | Proposto para revisão |
| **Data** | Reunião técnica de quinta-feira, 09:00, registrada em [TRANSCRICAO.md](../TRANSCRICAO.md) |
| **Revisores** | Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança) |
| **Revisão obrigatória** | Sofia, com pelo menos dois dias úteis para revisar o código de segurança antes do deploy ([09:46] Sofia) |

## Resumo executivo (TL;DR)

Propomos notificar clientes B2B quando o status dos pedidos deles muda, por meio de **webhooks outbound**. Os eventos são gravados em uma **tabela outbox no MySQL**, na mesma transação da mudança de status, e entregues por um **worker em processo separado**, que faz **polling a cada 2 segundos**. Falhas são retentadas com **backoff 1m/5m/30m/2h/12h (5 tentativas)** e depois vão para uma **DLQ em tabela separada**, com replay manual por endpoint ADMIN. Cada entrega é assinada com **HMAC-SHA256** usando uma **secret por endpoint**, com rotação e grace period de 24h. A garantia é **at-least-once**, e o cliente deduplica pelo header `X-Event-Id`. O módulo segue os padrões existentes do projeto. Prazo estimado: três sprints, com a revisão de segurança incluída ([09:47] Larissa).

## Contexto e problema

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram formalmente para ser notificados em tempo real quando o status dos pedidos deles muda. Hoje eles consultam `GET /orders` periodicamente, o que deixa a integração lenta e cara; a Atlas indicou que pode migrar para um concorrente se isso não for entregue até o fim do trimestre ([09:00] Marcos). Para os clientes, qualquer coisa abaixo de 10 segundos já é "tempo real" ([09:02] Marcos). A Atlas quer a entrega para o fim de novembro ([09:45] Marcos).

A aplicação atual é um OMS em Node.js + TypeScript com Express e Prisma/MySQL. A mudança de status ocorre em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de uma transação que atualiza o pedido, grava o histórico e ajusta estoque. Não existe hoje nenhum mecanismo de eventos ou notificações externas.

## Proposta técnica

Visão geral da solução decidida na reunião (resumo em [09:48] Larissa):

1. **Captura do evento (outbox).** Ao mudar o status de um pedido, a mesma transação SQL insere o evento em `webhook_outbox`, já com o payload renderizado (snapshot). Se a transação falha, o evento não existe; se confirma, o evento está garantido ([09:06] Diego, [09:52] Larissa). O evento só é inserido se algum webhook ativo do cliente estiver inscrito naquele status ([09:34] Bruno). Ver [ADR-001](./adrs/ADR-001-outbox-no-mysql.md).
2. **Entrega (worker).** Um processo separado, `src/worker.ts`, lê os pendentes a cada 2 segundos, em ordem de criação, e envia um `POST` HTTP para a URL cadastrada, com timeout de 10 segundos ([09:09] Diego, [09:11] Diego, [09:42] Diego). Ver [ADR-005](./adrs/ADR-005-worker-em-processo-separado-com-polling.md).
3. **Resiliência.** Em caso de falha ou timeout, o evento é reagendado com backoff de 1m, 5m, 30m, 2h e 12h; após 5 tentativas, vai para `webhook_dead_letter`. Um ADMIN pode recolocá-lo na outbox via `POST /admin/webhooks/dead-letter/:id/replay` ([09:17] Larissa, [09:18] Diego). Ver [ADR-002](./adrs/ADR-002-retry-com-backoff-e-dlq.md).
4. **Segurança.** Cada entrega leva `X-Signature` com HMAC-SHA256 do corpo, calculado com a secret do endpoint. A secret é gerada pela plataforma, é única por endpoint e pode ser rotacionada com 24h de validade para a anterior ([09:21] Sofia, [09:22] Sofia, [09:31] Marcos). URLs precisam ser `https` ([09:23] Sofia). Ver [ADR-003](./adrs/ADR-003-hmac-sha256-e-secret-por-endpoint.md).
5. **Semântica de entrega.** At-least-once; cada evento tem um UUID enviado em `X-Event-Id`, que o cliente usa para deduplicar ([09:25] Diego, [09:26] Larissa). Ver [ADR-004](./adrs/ADR-004-at-least-once-com-x-event-id.md).
6. **API de configuração.** CRUD de webhooks autenticado pelo JWT atual (qualquer role autenticada, por enquanto), com filtro de status por webhook; histórico de entregas por webhook; replay da DLQ restrito a ADMIN ([09:31] Marcos a [09:37] Sofia). Ver [ADR-006](./adrs/ADR-006-reuso-dos-padroes-existentes.md).

O detalhamento de fluxos, contratos, erros e integração com o código está no [FDD](./FDD.md); o problema, o escopo e as métricas de produto estão no [PRD](./PRD.md).

## Alternativas consideradas

| Alternativa | Onde foi discutida | Trade-off que levou ao descarte |
| --- | --- | --- |
| **Disparo HTTP síncrono no service de pedidos** | [09:03] Larissa, [09:04] Bruno, [09:06] Diego | Uma chamada HTTP dentro da transação de mudança de status faria um cliente lento travar mudanças de status de outros pedidos, e a indisponibilidade do cliente não pode causar rollback do status. "Síncrono está fora de questão" ([09:06] Diego). |
| **Redis Streams ou broker semelhante** | [09:07] Larissa, [09:07] Diego | Exigiria subir mais infraestrutura; para um time pequeno, Redis Cluster seria overengineering. A outbox no MySQL existente resolve. |
| **Trigger do banco para acordar o worker** | [09:09] Bruno, [09:09] Diego | O MySQL não tem listener nativo como o `NOTIFY/LISTEN` do Postgres; a trigger só executa SQL e não notifica processo externo. Polling de 2 segundos atende o requisito de menos de 10 segundos. |
| **Retry indefinido com backoff** | [09:15] Diego | Eventos poderiam ficar pendurados para sempre se o cliente sumisse. |
| **Apenas 3 tentativas** | [09:16] Bruno, [09:16] Diego | Três tentativas em cerca de 30 minutos matariam o evento durante uma indisponibilidade de manhã; já houve cliente com duas horas de manutenção planejada. |
| **Garantia exactly-once** | [09:25] Diego | Exigiria coordenação dos dois lados e seria muito mais complexa; at-least-once com `event_id` resolve 99% dos casos. |
| **Secret global da plataforma** | [09:21] Sofia | Se uma secret vazasse, vazariam todas. |

## Questões em aberto

| Questão | Situação na reunião |
| --- | --- |
| **Rate limiting de envio para o cliente** (por exemplo, 50 pedidos mudando de status em um minuto) | Levantada por Diego; fora do escopo por enquanto. "A gente observa e implementa se virar problema", registrado como "observar e decidir depois" ([09:38] Diego, [09:39] Larissa). |
| **Escala com múltiplos workers** e manutenção da ordem por `order_id` | Particionar por `order_id` ou usar lock pessimista foi citado como "problema do futuro"; hoje vale single-worker ([09:13] Diego). A limitação de ordenação está documentada ([09:13] Larissa). |
| **Aviso por e-mail ao cliente quando o webhook falha** (por exemplo, 3 falhas seguidas) | Fora de escopo desta fase; talvez na próxima, depois de medir o impacto. Anotado como "futuro" ([09:37] Larissa, [09:38] Marcos). |
| **Endurecimento das permissões do CRUD de webhooks** | "Por enquanto" qualquer role autenticada pode usar o CRUD; "mais pra frente a gente pode endurecer" ([09:36] Marcos, [09:37] Sofia). |

## Impacto e riscos

**Impacto**
- **Pedidos:** `changeStatus` passa a gravar na outbox dentro da transação; uma falha nessa gravação causa rollback da mudança de status ([09:40] Bruno).
- **Banco:** novas tabelas (configuração de webhook, outbox, DLQ e histórico de entregas) no MySQL existente.
- **Operação:** um novo processo (worker) para implantar e monitorar, com sua própria instância de `PrismaClient` ([09:30] Bruno).
- **Clientes:** precisam expor endpoint `https`, validar a assinatura e deduplicar por `X-Event-Id` ([09:23] Sofia, [09:25] Diego). Marcos vai documentar isso no portal de desenvolvedores ([09:26] Marcos, [09:40] Marcos).

**Riscos**
- Indisponibilidade longa do cliente leva o evento à DLQ depois de quase 15 horas; sem aviso automático, a recuperação depende do replay manual ([09:17] Diego, [09:37] Larissa).
- Vazamento de secret pelo cliente, como já ocorreu em log de aplicação ([09:22] Diego); mitigado por secret por endpoint e rotação ([09:21] Sofia).
- Duplicatas mal tratadas pelo cliente, já que a deduplicação é responsabilidade dele ([09:25] Sofia).
- Eventos fora de ordem se no futuro houver mais de um worker ([09:12] Diego).

## Decisões relacionadas

- [ADR-001: Padrão Outbox no MySQL](./adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Política de retry com backoff exponencial e DLQ em tabela separada](./adrs/ADR-002-retry-com-backoff-e-dlq.md)
- [ADR-003: Autenticação das entregas com HMAC-SHA256 e secret por endpoint](./adrs/ADR-003-hmac-sha256-e-secret-por-endpoint.md)
- [ADR-004: Garantia at-least-once com deduplicação por X-Event-Id](./adrs/ADR-004-at-least-once-com-x-event-id.md)
- [ADR-005: Worker em processo separado com polling de 2 segundos](./adrs/ADR-005-worker-em-processo-separado-com-polling.md)
- [ADR-006: Reuso dos padrões existentes do projeto](./adrs/ADR-006-reuso-dos-padroes-existentes.md)

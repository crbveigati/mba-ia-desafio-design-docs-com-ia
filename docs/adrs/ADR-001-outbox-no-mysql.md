# ADR-001: Padrão Outbox no MySQL

- **Status:** Aceito
- **Data:** reunião técnica de quinta-feira, 09:00 (transcrição `TRANSCRICAO.md`)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram para ser notificados quando o status dos pedidos deles muda ([09:00] Marcos). Hoje a mudança de status acontece em uma transação SQL dentro de `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), que atualiza `orders`, insere em `order_status_history` e, conforme a transição, debita ou repõe `stock_quantity` em `products` (`prisma/schema.prisma`).

A primeira pergunta da reunião foi se o webhook seria disparado de forma síncrona dentro do service de pedidos ou por meio de fila/outbox ([09:03] Larissa). O envio síncrono foi descartado porque um cliente lento travaria a mudança de status de outros pedidos e porque a indisponibilidade do cliente não pode causar rollback da mudança de status ([09:04] Bruno).

## Decisão

Usar o **padrão Outbox no MySQL já existente**. Quando o status do pedido muda, na mesma transação SQL que atualiza `orders` e insere em `order_status_history`, é inserida uma linha em uma tabela `webhook_outbox` com o evento. Um worker separado lê essa tabela e faz as chamadas HTTP ([09:06] Diego). Assim, se a transação principal commitou, o evento foi registrado; se deu rollback, o evento some junto ([09:06] Diego).

Pontos complementares registrados na reunião:

- A tabela tem índice no campo de status (pendente, processando, falhou, entregue) e em `created_at`; o worker lê só os pendentes em batch pequeno ([09:08] Diego).
- O arquivamento de linhas entregues depois de cerca de 30 dias fica fora do escopo desta feature ([09:08] Diego).
- O evento guarda o **payload renderizado (snapshot) no momento da inserção**, para refletir o estado do pedido quando o status mudou ([09:52] Larissa, [09:52] Diego).
- O id da outbox é **UUID**, seguindo o padrão do projeto, em que tudo é uuid ([09:51] Larissa; `@default(uuid()) @db.Char(36)` em `prisma/schema.prisma`).
- A integração no código acontece em `changeStatus`: se a inserção na outbox falhar, a transação inteira faz rollback ([09:40] Bruno). A chamada proposta é `publishWebhookEvent(tx, order, fromStatus, toStatus)`, recebendo o client transacional ([09:41] Bruno).
- O filtro por status de interesse é aplicado **na inserção** na outbox: se nenhum webhook do cliente quer aquele status, nada é inserido ([09:33] Marcos, [09:34] Bruno).

Decisão registrada em [09:08] Larissa: "Tá decidido então: outbox em MySQL."

## Alternativas Consideradas

### Disparo HTTP síncrono dentro do `changeStatus`
Descartado. A transação de mudança de status já é pesada, e uma chamada HTTP no meio dela faria um cliente lento travar mudanças de status de outros pedidos; se o cliente estivesse fora do ar, não haveria como decidir por rollback ([09:04] Bruno). Diego reforçou: "Síncrono está fora de questão" ([09:06] Diego).

### Redis Streams (ou broker semelhante)
Descartado. Exigiria subir mais infraestrutura; para um time pequeno, subir Redis Cluster para isso seria overengineering, e a outbox no MySQL existente resolve ([09:07] Larissa, [09:07] Diego).

## Consequências

**Positivas**
- Atomicidade entre a mudança de status e o registro do evento, sem inconsistência possível ([09:06] Diego).
- Nenhuma infraestrutura nova: usa o MySQL e o Prisma já presentes (`src/config/database.ts`).
- A mudança de status deixa de depender da disponibilidade ou da velocidade do endpoint do cliente ([09:04] Bruno).

**Negativas / trade-offs**
- A entrega passa a ser assíncrona e depende do ciclo de polling do worker (2 segundos, ver ADR-005).
- A tabela `webhook_outbox` cresce e precisa de índices e, futuramente, de arquivamento, deixado fora do escopo ([09:08] Diego).
- **Trade-off explícito:** aceita-se mais uma tabela e um processo consumidor no banco existente em troca de não introduzir um broker (Redis) e de manter a consistência transacional que uma fila externa não daria dentro da mesma transação SQL.

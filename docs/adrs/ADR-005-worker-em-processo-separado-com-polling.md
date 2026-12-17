# ADR-005: Worker em processo separado com polling de 2 segundos

- **Status:** Aceito
- **Data:** reunião técnica de quinta-feira, 09:00 (transcrição `TRANSCRICAO.md`)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM)

## Contexto

Com a outbox no MySQL ([ADR-001](./ADR-001-outbox-no-mysql.md)), falta definir como e onde o consumidor lê os eventos pendentes e os envia. O requisito de negócio é que a notificação chegue em menos de 10 segundos, que é o que os clientes consideram "tempo real" ([09:02] Marcos).

## Decisão

- **Polling em loop**: a cada **2 segundos**, o worker busca os eventos pendentes mais antigos, processa e marca ([09:09] Diego). Larissa registrou: "Worker em polling, 2s" ([09:10] Larissa). Marcos confirmou que 2 segundos atendem ([09:10] Marcos).
- **Processo separado** da instância da API; se rodasse dentro da API, um reinício da API derrubaria o worker ([09:11] Diego). A proposta é uma entry-point nova, `src/worker.ts`, ao lado de `src/server.ts`, com um script `npm run worker` ([09:11] Larissa).
- O worker usa o **mesmo banco e a mesma stack**, com uma instância própria de `PrismaClient`, porque o client é por processo: mesmo `DATABASE_URL`, instância nova ([09:11] Bruno, [09:11] Diego, [09:30] Bruno). Hoje o client é criado em `src/config/database.ts` e a API sobe por `src/server.ts`.
- A lógica de processamento fica dentro do módulo, por exemplo `src/modules/webhooks/webhook.worker.ts` ou `webhook.processor.ts` ([09:28] Bruno).
- **Single-worker** por enquanto, com ordenação implícita por `order_id` ([09:12] Diego).

## Alternativas Consideradas

### Trigger do banco para ser mais reativo
Proposta por Bruno ([09:09] Bruno). Descartada: o MySQL não tem listener nativo como o `NOTIFY/LISTEN` do Postgres, e uma trigger só executa SQL, sem notificar processo externo; avisar o worker exigiria improvisos como escrever em arquivo ou chamar um endpoint ([09:09] Diego).

### Worker dentro do processo da API
Descartado: se a API reinicia, o worker se perde ([09:11] Diego).

### Múltiplos workers em paralelo
Adiado. Escalar para vários workers perderia a garantia de ordem; particionar por `order_id` ou usar lock pessimista ficou como "problema do futuro" ([09:12] Diego, [09:13] Diego).

## Consequências

**Positivas**
- O worker sobrevive a reinícios e deploys da API ([09:11] Diego).
- O polling de 2 segundos atende com folga o limite de 10 segundos ([09:09] Diego).
- Sem componente novo de infraestrutura.

**Negativas / trade-offs**
- Latência adicional de até 2 segundos no pior caso, aceita pela equipe ([09:10] Larissa).
- O polling consulta o banco a cada 2 segundos mesmo sem eventos pendentes.
- Mais um processo para implantar e monitorar, e uma instância extra de `PrismaClient` com seu próprio pool de conexões ([09:30] Bruno).
- **Trade-off explícito:** aceita-se até 2 segundos de latência e consultas periódicas ao banco em troca de simplicidade, já que o MySQL não oferece notificação nativa a processos externos.

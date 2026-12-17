# ADR-002: Política de retry com backoff exponencial e DLQ em tabela separada

- **Status:** Aceito
- **Data:** reunião técnica de quinta-feira, 09:00 (transcrição `TRANSCRICAO.md`)
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos), Marcos (PM)

## Contexto

O endpoint do cliente pode estar fora do ar quando o worker tenta entregar o evento ([09:14] Larissa). Era preciso definir quantas vezes e com que intervalo tentar de novo, e o que fazer quando as tentativas se esgotam. Também há o timeout: uma chamada HTTP que não responde em 10 segundos é tratada como falha e marcada para retry ([09:42] Diego).

## Decisão

- **Backoff exponencial**: depois de uma falha, tentar de novo após um intervalo crescente; depois de um teto de tentativas, considerar falha permanente e mover para a DLQ ([09:15] Diego).
- **5 tentativas**, com progressão **1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas**, totalizando quase 15 horas entre a primeira falha e a última tentativa ([09:15] Diego, [09:17] Diego).
- **DLQ em tabela separada** `webhook_dead_letter`, com o payload, o motivo da falha e o timestamp. Isso deixa a leitura da outbox principal mais limpa e serve de evidência para debug e reprocessamento ([09:18] Diego).
- **Reprocessamento manual** por endpoint administrativo: `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente ([09:18] Diego, [09:35] Diego). O replay exige a role ADMIN do JWT e reaproveita o `requireRole` existente, e deve registrar quem fez o replay, para auditoria ([09:36] Sofia, [09:36] Larissa).

Decisão registrada em [09:17] Larissa: "Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h."

## Alternativas Consideradas

### Retry indefinido com backoff
Descartado. Um evento poderia ficar pendurado para sempre se o cliente sumisse; cinco tentativas já cobrem uma janela de até 12 ou 24 horas ([09:15] Diego).

### Apenas 3 tentativas
Descartado. Seria agressivo demais: se o cliente ficasse indisponível pela manhã, três tentativas em 30 minutos encerrariam o evento, e já houve cliente com indisponibilidade de duas horas em manutenção planejada ([09:16] Bruno propôs; [09:16] Diego descartou).

### Marcar o evento como "failed" na própria outbox, sem tabela de DLQ
Alternativa levantada por Larissa ([09:17] Larissa). Diego preferiu a tabela separada, por deixar a leitura da outbox principal mais limpa e guardar evidência para debug e reprocessamento ([09:18] Diego).

## Consequências

**Positivas**
- Indisponibilidades longas do cliente (até quase 15 horas) são cobertas sem perder o evento ([09:17] Diego).
- Falhas permanentes ficam visíveis e recuperáveis pelo replay administrativo ([09:18] Diego).
- O replay é restrito a ADMIN e auditável ([09:36] Sofia).

**Negativas / trade-offs**
- Um evento pode levar quase 15 horas até chegar à DLQ, e o cliente só fica sabendo pelo histórico de entregas, já que aviso por e-mail ficou para uma fase futura ([09:37] Larissa).
- Mais uma tabela e um endpoint administrativo para manter.
- **Trade-off explícito:** aceita-se uma janela longa de retentativas e a necessidade de intervenção manual na DLQ em troca de não perder eventos de clientes temporariamente indisponíveis e de não manter eventos pendurados indefinidamente.

# ADR-004: Garantia at-least-once com deduplicação por X-Event-Id

- **Status:** Aceito
- **Data:** reunião técnica de quinta-feira, 09:00 (transcrição `TRANSCRICAO.md`)
- **Decisores:** Diego (Plataforma), Larissa (Tech Lead), Sofia (Segurança), Marcos (PM)

## Contexto

Com retries ([ADR-002](./ADR-002-retry-com-backoff-e-dlq.md)), uma entrega pode ser reenviada, por exemplo se o cliente processou o evento mas a resposta se perdeu. Era preciso definir qual garantia de entrega oferecer e como o cliente lida com duplicatas.

## Decisão

- A entrega é **at-least-once**: o mesmo evento pode chegar mais de uma vez ao cliente, que precisa estar preparado ([09:24] Diego).
- Cada envio leva o header **`X-Event-Id`**, com um UUID gerado quando o evento entra na outbox, único por evento. Se receber duas vezes, o cliente deduplica pelo `event_id` ([09:25] Diego).
- Os demais headers de cada entrega: `X-Signature` (HMAC), `X-Timestamp` (timestamp do envio, para o cliente detectar replay attack se quiser), `Content-Type: application/json` ([09:44] Diego) e `X-Webhook-Id` (id do cadastro de webhook, para clientes com vários endpoints) ([09:44] Sofia).

Decisão registrada em [09:26] Larissa: "At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão."

## Alternativas Consideradas

### Garantia exactly-once
Descartada. Exigiria coordenação dos dois lados e seria muito mais complexa; at-least-once com `event_id` resolve 99% dos casos ([09:25] Diego).

## Consequências

**Positivas**
- Implementação simples do lado da plataforma, compatível com retries.
- Segue o padrão de mercado: Stripe e GitHub fazem assim ([09:25] Diego).

**Negativas / trade-offs**
- A responsabilidade de deduplicar passa para o cliente ([09:25] Sofia). Marcos se comprometeu a documentar isso com destaque no portal de desenvolvedores ([09:26] Marcos).
- **Trade-off explícito:** aceita-se transferir a deduplicação para o cliente em troca de não implementar coordenação exactly-once entre os dois lados.

## Limitação conhecida de ordenação

Não há garantia de ordenação global: a ordem é garantida apenas por `order_id` e enquanto houver um único worker ([09:12] Diego, [09:13] Larissa). Os clientes nunca pediram ordenação global ([09:14] Marcos).

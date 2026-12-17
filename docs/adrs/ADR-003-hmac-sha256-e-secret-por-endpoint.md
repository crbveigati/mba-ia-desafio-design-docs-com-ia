# ADR-003: Autenticação das entregas com HMAC-SHA256 e secret por endpoint

- **Status:** Aceito
- **Data:** reunião técnica de quinta-feira, 09:00 (transcrição `TRANSCRICAO.md`)
- **Decisores:** Sofia (Segurança), Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)

## Contexto

Os webhooks expõem dados de pedidos para um endpoint fora da infraestrutura da empresa. O cliente precisa conseguir validar que a requisição veio realmente da plataforma e que ninguém adulterou o payload no caminho ([09:19] Sofia). A feature é apenas outbound: os eventos saem da plataforma para os clientes, que querem receber, não enviar ([09:02] Marcos, [09:03] Sofia).

## Decisão

- **HMAC-SHA256 sobre o corpo do request**, com a assinatura enviada em um header como `X-Signature`; o cliente verifica do lado dele ([09:20] Sofia, [09:22] Sofia).
- **Secret única por endpoint de webhook**, e não uma secret global da plataforma, para que o vazamento de uma não comprometa todas ([09:21] Sofia). A configuração do webhook armazena url, secret, `customer_id` e estado ativo ([09:21] Bruno).
- A secret é **gerada pela plataforma** e devolvida na criação do webhook ([09:31] Marcos).
- **Rotação de secret** por um endpoint da API: ao rotacionar, a secret antiga continua válida por **24 horas** em paralelo, para o cliente migrar seus sistemas; depois disso, a antiga deixa de valer ([09:21] Sofia). A rotação importa porque já houve cliente que vazou a secret em log da própria aplicação ([09:22] Diego).

Decisão registrada em [09:22] Sofia: "Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint, suporte a rotação com grace period de 24h."

Requisitos de segurança relacionados, classificados na reunião como requisitos e não como decisões arquiteturais separadas:
- URL do webhook obrigatoriamente `https`; `http` é recusado com erro de validação no schema Zod ([09:23] Sofia).
- Limite de 64KB por payload; se ultrapassar, erro, sem truncar ([09:23] Sofia, [09:24] Diego, [09:24] Larissa).

A Sofia pediu pelo menos dois dias úteis para revisar o código de segurança antes do deploy, em especial HMAC e geração de secret ([09:46] Sofia).

## Alternativas Consideradas

### Secret global da plataforma
Descartada por Sofia: se uma secret global vazasse, vazariam todas ([09:21] Sofia).

### Não assinar as entregas
Alternativa plausível, não defendida na reunião. Não atende ao requisito de o cliente validar a origem e a integridade do payload ([09:19] Sofia).

## Consequências

**Positivas**
- O cliente consegue verificar autenticidade e integridade de cada entrega ([09:19] Sofia).
- O impacto de um vazamento fica restrito a um endpoint ([09:21] Sofia).
- A rotação com grace period permite trocar a secret sem perder entregas ([09:21] Sofia).

**Negativas / trade-offs**
- Durante as 24 horas de grace period, duas secrets são válidas ao mesmo tempo, o que prolonga a janela de uma secret antiga vazada.
- É preciso armazenar e proteger as secrets dos endpoints (detalhe de armazenamento não discutido na reunião).
- **Trade-off explícito:** aceita-se a complexidade de gerenciar uma secret por endpoint e a janela de 24 horas em troca de isolamento entre clientes e de rotação sem interrupção. A assinatura é simétrica, então o cliente também guarda a secret e precisa protegê-la ([09:22] Diego).

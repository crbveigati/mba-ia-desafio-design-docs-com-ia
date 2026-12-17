# Da Reunião ao Documento: Design Docs Gerados por IA

Pacote de design docs do **Sistema de Webhooks de Notificação de Pedidos** do OMS, produzido a partir da transcrição da reunião técnica ([TRANSCRICAO.md](TRANSCRICAO.md)) e do código da aplicação.

> **Autoria e processo.** Esta entrega foi produzida pelo **Grok Bot**, um agente de IA, sob a direção de Carlos Veiga. O agente leu o enunciado, a transcrição e o código, escreveu os documentos, fez a revisão crítica contra as fontes e rodou o script de verificação descrito abaixo. Não houve uso de outras ferramentas de IA nesta entrega.

O enunciado original do desafio está no repositório base: [devfullcycle/mba-ia-desafio-design-docs-com-ia](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Sobre o desafio

A tarefa é transformar uma reunião técnica de cerca de 55 minutos, registrada apenas em transcrição, em documentação acionável para implementar webhooks de notificação de pedidos: PRD, RFC, FDD, ADRs e um tracker de rastreabilidade. A regra central é que todo requisito, decisão ou restrição precisa ter origem identificável na transcrição ou no código, e que o que foi descartado ou adiado na reunião não pode aparecer como requisito.

O código da aplicação (`src/`, `prisma/`, `tests/` e configurações) não foi alterado; ele serviu só como contexto.

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
| --- | --- |
| **Grok Bot** (agente de IA com acesso a terminal e arquivos) | Única ferramenta de IA. Leu o enunciado, a `TRANSCRICAO.md` e os arquivos de `src/`, `prisma/` e `tests/`; extraiu decisões, requisitos, descartes e pendências; escreveu todos os documentos; revisou cada afirmação contra a fonte; escreveu e executou o script de verificação de timestamps, caminhos e links. |
| Scripts Python/shell no terminal | Apoio determinístico, sem IA: conferir que cada `[hh:mm] Nome` citado existe na transcrição, que cada caminho citado existe no repositório e que os links relativos funcionam. |

## Workflow adotado

1. **Reconhecimento.** Leitura do enunciado e dos critérios de aceite, depois da transcrição inteira e do código: `prisma/schema.prisma`, `src/modules/orders/order.service.ts` (transação do `changeStatus`), `src/modules/orders/order.status.ts`, `src/shared/errors/`, `src/middlewares/`, `src/shared/logger/index.ts`, `src/app.ts`, `src/routes/index.ts` e `src/server.ts`.
2. **Mapa da reunião.** Separação do que foi dito em quatro grupos: decisões fechadas (as seis principais), requisitos funcionais e não funcionais, itens descartados ou adiados (e-mail, dashboard, rate limiting, arquivamento, múltiplos workers, exactly-once) e pontos decididos depois do encerramento formal (UUID e snapshot, entre [09:51] e [09:52]).
3. **ADRs primeiro.** Seis ADRs, um para cada decisão principal.
4. **RFC.** Proposta consolidada, com alternativas descartadas e questões em aberto, apontando para os ADRs.
5. **FDD.** Fluxos, contratos, matriz de erros `WEBHOOK_`, resiliência, observabilidade e a seção "Integração com o sistema existente", com caminhos reais conferidos no repositório.
6. **PRD.** Consolidação de produto: problema, métricas, escopo e fora de escopo, requisitos, riscos.
7. **Tracker.** Varredura dos documentos prontos, com uma linha por item e a origem correspondente.
8. **Verificação automática e revisão.** Script que valida citações, caminhos, links e contagens; correções; nova verificação.
9. **README do processo**, por último.

## Prompts customizados

Os prompts abaixo são as instruções dirigidas que orientaram cada etapa. Foram escritos para este desafio, com as restrições do enunciado embutidas.

**Prompt 1: extração dirigida da transcrição, separando o que não entra**

```text
Leia TRANSCRICAO.md inteira. Monte quatro listas, cada item com timestamp e falante exatos no formato [hh:mm] Nome:
1. Decisões fechadas (procure frases como "decidido", "tá decidido", "anotado", "decisão").
2. Requisitos funcionais e não funcionais explícitos, com números (tentativas, intervalos, limites, timeouts).
3. Itens DESCARTADOS ou ADIADOS, com quem descartou e o motivo. Estes não podem virar requisito.
4. Pontos levantados e não decididos (questões em aberto).
Inclua o trecho final depois de "Marcos saiu", porque há decisões ali.
Não complete lacunas com o que seria razoável: se a reunião não definiu algo (por exemplo, o caminho de um endpoint), marque como "não definido".
```

**Prompt 2: mapeamento do código existente para a integração**

```text
Percorra src/, prisma/schema.prisma e package.json. Liste os caminhos reais de:
- a transação de mudança de status (OrderService.changeStatus) e o que ela grava;
- a máquina de estados do pedido;
- as classes de erro e o padrão de códigos;
- o middleware requireRole e onde ele já é usado;
- o error middleware e o formato de resposta de erro;
- o logger Pino e sua lista de redact;
- onde as rotas são montadas e qual o prefixo da API;
- a criação do PrismaClient e a entry-point do servidor.
Para cada um, diga como o módulo de webhooks se integra. Não cite arquivo que você não abriu.
```

**Prompt 3: revisão crítica contra as fontes**

```text
Para cada afirmação técnica dos documentos (PRD, RFC, FDD, ADRs), responda: de onde saiu?
- Se vier da transcrição, mostre o [hh:mm] Nome e confira se o falante e o conteúdo batem.
- Se vier do código, mostre o caminho e o trecho.
- Se não vier de nenhum dos dois, marque como proposta de design e diga isso no texto, ou remova.
Aponte também qualquer item descartado na reunião que tenha aparecido como requisito, e qualquer afirmação sobre o código que o código contradiga.
```

## Iterações e ajustes

Foram cinco ciclos principais de geração, revisão e ajuste:

1. **Primeira versão dos ADRs e conferência das decisões.** A leitura inicial tratava a reunião como encerrada no resumo de [09:48] Larissa. A revisão do fim da transcrição mostrou duas decisões tomadas depois, com Diego e Bruno ainda na call: ids UUID para a outbox ([09:51] Larissa) e payload gravado como snapshot na inserção ([09:52] Larissa, [09:52] Bruno). As duas entraram no ADR-001 e no FDD.
2. **Caminhos de endpoints não definidos na reunião.** Um rascunho apresentava `POST /api/v1/webhooks`, `PATCH /api/v1/webhooks/:id` e `POST /api/v1/webhooks/:id/rotate-secret` como se tivessem sido definidos. A transcrição só fixa `GET /webhooks/:id/deliveries` ([09:34] Marcos) e `POST /admin/webhooks/dead-letter/:id/replay` ([09:35] Diego), e diz que o `customer_id` vai "no body ou no path" ([09:32] Larissa). O FDD passou a dizer explicitamente quais caminhos são proposta de design.
3. **Ambiguidades registradas em vez de resolvidas em silêncio.** A reunião definiu "5 tentativas" e a progressão 1m/5m/30m/2h/12h ([09:17] Larissa), mas não disse se a entrega original conta entre as cinco. Também não definiu se cada linha da outbox é um evento ou um evento por webhook inscrito. O FDD registra a interpretação adotada e marca os dois pontos para confirmação na revisão.
4. **Afirmação sobre o código corrigida.** O FDD dizia que bastava incluir `secret` na lista de `redact` do Pino. A leitura de `src/shared/logger/index.ts` mostrou que a lista atual cobre `authorization`, `cookie`, `password`, `passwordHash`, `token` e `accessToken`, e que o logger é criado na importação do módulo. O texto foi corrigido: a recomendação passou a ser não passar a secret aos logs.
5. **Verificação automática.** O script de verificação encontrou a linha `PRD-RISK-04` do PRD sem correspondência no tracker, e ela foi adicionada. Ele também sinalizou arquivos propostos do módulo de webhooks (por exemplo `src/modules/webhooks/webhook.worker.ts`), que ainda não existem porque a feature não foi implementada; eles estão identificados como propostos.

Resultado da verificação final: todas as citações `[hh:mm] Nome` dos documentos existem na transcrição; todos os caminhos de arquivos existentes citados existem; 135 linhas no tracker, 81,5% com fonte `TRANSCRICAO` válida e 25 com fonte `CODIGO` e caminho real; todos os links relativos funcionam.

## Como navegar a entrega

| Arquivo | Conteúdo |
| --- | --- |
| [docs/PRD.md](docs/PRD.md) | Problema, público, objetivos e métricas, escopo e fora de escopo, requisitos funcionais e não funcionais, riscos, critérios de aceitação e testes |
| [docs/RFC.md](docs/RFC.md) | Proposta técnica para revisão, alternativas descartadas, questões em aberto e links para os ADRs |
| [docs/adrs/ADR-001-outbox-no-mysql.md](docs/adrs/ADR-001-outbox-no-mysql.md) | Padrão Outbox no MySQL |
| [docs/adrs/ADR-002-retry-com-backoff-e-dlq.md](docs/adrs/ADR-002-retry-com-backoff-e-dlq.md) | Retry com backoff e DLQ em tabela separada |
| [docs/adrs/ADR-003-hmac-sha256-e-secret-por-endpoint.md](docs/adrs/ADR-003-hmac-sha256-e-secret-por-endpoint.md) | HMAC-SHA256 e secret por endpoint |
| [docs/adrs/ADR-004-at-least-once-com-x-event-id.md](docs/adrs/ADR-004-at-least-once-com-x-event-id.md) | At-least-once com `X-Event-Id` |
| [docs/adrs/ADR-005-worker-em-processo-separado-com-polling.md](docs/adrs/ADR-005-worker-em-processo-separado-com-polling.md) | Worker em processo separado com polling de 2s |
| [docs/adrs/ADR-006-reuso-dos-padroes-existentes.md](docs/adrs/ADR-006-reuso-dos-padroes-existentes.md) | Reuso dos padrões existentes do projeto |
| [docs/FDD.md](docs/FDD.md) | Especificação de implementação: fluxos, contratos, erros, resiliência, observabilidade e integração com o código |
| [docs/TRACKER.md](docs/TRACKER.md) | Rastreabilidade de cada item à transcrição ou ao código |

**Ordem sugerida de leitura:** PRD (por que e o quê), RFC (como pretendemos resolver e o que está em aberto), ADRs (por que cada decisão), FDD (como construir) e, por fim, o Tracker para conferir a origem de qualquer item.

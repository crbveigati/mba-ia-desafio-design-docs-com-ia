# ADR-006: Reuso dos padrões existentes do projeto

- **Status:** Aceito
- **Data:** reunião técnica de quinta-feira, 09:00 (transcrição `TRANSCRICAO.md`)
- **Decisores:** Larissa (Tech Lead), Bruno (Pedidos), Diego (Plataforma), Sofia (Segurança)

## Contexto

A codebase tem um padrão claro: cada domínio é um módulo em `src/modules` com controller, service, repository, routes e schemas ([09:27] Bruno). Também há um padrão de erros e um logger compartilhado. A feature de webhooks precisa se encaixar nesse desenho.

## Decisão

Reuso máximo do que já existe ([09:30] Larissa):

- **Estrutura modular**: nova pasta `src/modules/webhooks` com a mesma estrutura dos outros módulos ([09:27] Bruno). As rotas do módulo são registradas no roteador da API em `src/routes/index.ts`, montado sob `/api/v1` em `src/app.ts`.
- **Erros**: classes derivadas de `AppError`, como as existentes `InsufficientStockError` e `InvalidStatusTransitionError`, com códigos no padrão `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED` etc. ([09:28] Bruno). Prefixo `WEBHOOK_` para tudo do módulo ([09:29] Larissa). As classes ficam em `src/shared/errors/http-errors.ts` e `src/shared/errors/app-error.ts`.
- **Error middleware centralizado**: já trata `AppError`, Zod e Prisma e vai tratar os erros do módulo sem mudanças ([09:29] Bruno); ver `src/middlewares/error.middleware.ts`.
- **Logger Pino**: já usado no projeto inteiro; nada novo ([09:29] Bruno); ver `src/shared/logger/index.ts`.
- **Schemas Zod** e o middleware `validate` (`src/middlewares/validate.middleware.ts`), que já converte erros do Zod em `ValidationError`.
- **Autenticação e autorização**: `authenticate` e `requireRole` de `src/middlewares/auth.middleware.ts`; o replay da DLQ exige role ADMIN e reaproveita o `requireRole` ([09:36] Larissa), como já faz `src/modules/users/user.routes.ts`.
- **UUID** como identificador, seguindo o padrão do projeto ([09:51] Larissa).

Decisão registrada em [09:30] Larissa: "Decisão: reuso máximo do que já existe."

## Alternativas Consideradas

### Introduzir bibliotecas ou padrões novos (por exemplo, outro logger ou um formato de erro próprio do módulo)
Alternativa plausível, rejeitada na reunião: "Não vamos botar nada novo" sobre o logger ([09:29] Bruno), e os códigos de erro devem seguir o padrão existente ([09:28] Bruno).

### Infraestrutura separada para o worker (outro banco ou stack)
Descartada: o worker usa o mesmo banco e a mesma stack, só não o mesmo processo ([09:11] Diego).

## Consequências

**Positivas**
- Curva de aprendizado baixa para o time, que já conhece os padrões.
- Respostas de erro consistentes com o restante da API (`{ "error": { "code", "message", "details" } }`, formato de `src/middlewares/error.middleware.ts`).
- Menos dependências e menos código de infraestrutura.

**Negativas / trade-offs**
- O módulo de webhooks fica acoplado às convenções atuais; mudanças futuras nesses padrões afetam também os webhooks.
- O worker, por não ser HTTP, não passa pelo error middleware e precisa tratar e registrar seus próprios erros com o Pino.
- **Trade-off explícito:** aceita-se seguir convenções existentes, mesmo quando uma solução específica para processamento assíncrono pudesse ser mais expressiva, em troca de consistência e simplicidade.

# Estudos de Confiabilidade
**Estudos** - Transações, idempotência, outbox, testes de integração. 
**Entregue** - Correção do ckeckout, com testes. 

Semanas 1 e 2: transações e concorrência

- Transações no EF Core (https://learn.microsoft.com/pt-br/ef/core/saving/transactions) (PT)
- Conflitos de concorrência no EF Core (https://learn.microsoft.com/pt-br/ef/core/saving/concurrency) (PT)
- Níveis de isolamento no SQL Server (https://learn.microsoft.com/pt-br/sql/t-sql/statements/set-transaction-isolation-level-transact-sql) (PT), o banco do projeto da AttentusTI

Pratique: faça dois pedidos disputarem o último item do estoque e impeça a venda dupla.

Semanas 3 e 4: idempotência

- Retries e idempotência (https://docs.asaas.com/docs/retries-e-idempot%C3%AAncia) e cobrança duplicada após retry (https://docs.asaas.com/docs/cobran%C3%A7a-duplicada-ap%C3%B3s-retry-sem-idempot%C3%AAncia), do Asaas (PT). Comece por aqui: é o seu gateway e quase o seu problema do checkout.
- Idempotência em webhooks (https://docs.asaas.com/docs/como-implementar-idempotencia-em-webhooks), do Asaas (PT)
- Quando o código idempotente mente para você (https://balta.io/articles/quando-o-codigo-idempotente-mente-para-voce), da balta.io (PT, 6 min)
- Chaves de idempotência no estilo Stripe (https://brandur.org/idempotency-keys) (EN, mais avançado)

Pratique: envie a mesma requisição 5 vezes em paralelo e garanta uma única cobrança.

Semanas 5 e 6: outbox

- Transactional outbox (https://microservices.io/patterns/data/transactional-outbox.html) (EN): o conceito
- Outbox do zero em .NET (https://www.youtube.com/watch?v=RjO2AH8JmV8), de Milan Jovanović (vídeo, EN, 24 min)
- Outbox com EF Core 10 (https://www.dotnet-guide.com/tutorials/distributed-systems/transactional-outbox-ef-core/) (EN): passo a passo

Pratique: derrube a aplicação entre gravar e enviar. Nada pode se perder.

Semanas 7 e 8: testes de integração

- Testcontainers + .NET (https://www.youtube.com/watch?v=BJfBH7i-0VE), do Canal dotNET (vídeo, PT, 19 min)
- Testes de integração no ASP.NET Core (https://learn.microsoft.com/pt-br/aspnet/core/test/integration-tests) (PT)
- Testcontainers com SQL Server (https://dotnet.testcontainers.org/modules/mssql/) (EN)

Pratique: transforme os três exercícios anteriores em testes automatizados.

┌─────────────┬─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┬─────────┐
│ Plataforma  │                                                                            Conteúdo                                                                             │ Quando  │
├─────────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┼─────────┤
│ balta.io    │ Fundamentos dos Microsserviços (https://balta.io/cursos/fundamentos-microsservicos) (2h): transações distribuídas e retry                                       │ Semana  │
│             │                                                                                                                                                                 │ 3       │
├─────────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┼─────────┤
│ balta.io    │ Trabalhando com mensageria no .NET (https://balta.io/events/mensageria-dotnet-evento): RabbitMQ, Kafka e Azure                                                  │ Semana  │
│             │                                                                                                                                                                 │ 5       │
├─────────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┼─────────┤
│ Pluralsight │ Creating Background Services (https://www.pluralsight.com/courses/asp-dot-net-core-6-dot-net-6-creating-background-services): base do processo que envia o      │ Semana  │
│             │ outbox                                                                                                                                                          │ 5       │
├─────────────┼─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┼─────────┤
│ Pluralsight │ Procure no catálogo "Guided: Testing ASP.NET Core 10 Web APIs". O link não abriu sem login                                                                      │ Semana  │
│             │                                                                                                                                                                 │ 7       │
└─────────────┴─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┴─────────┘

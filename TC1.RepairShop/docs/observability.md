# Contrato de observabilidade (Datadog)

O monitoramento roda no Datadog e é provisionado pelo stack `observability/` do
[tc1-repairshop-infra-k8s](https://github.com/Gabrielxtw/tc1-repairshop-infra-k8s): agent no cluster,
métricas, monitores, dashboard e teste de uptime. A decisão está no
[ADR-003](adr/ADR-003-observabilidade-com-datadog.md).

Parte dos requisitos do Tech Challenge depende do que a **API** emite. Este documento lista o que a
aplicação precisa entregar. Os nomes abaixo são um contrato: as métricas e os alertas do Datadog
procuram exatamente esses nomes, então mudar um deles aqui exige mudar também o stack `observability/`.

| Requisito do Tech Challenge | O que a aplicação precisa ter |
|---|---|
| Latência das APIs | Labels do Datadog no Deployment (seção 1) |
| Healthchecks e uptime | Endpoints `/health` e probes (seção 2) |
| Logs estruturados (JSON) com correlação entre requisições | Logs em JSON e correlation id (seções 3 e 4) |
| Alertas para falhas no processamento de OS | Evento `ServiceOrderProcessingFailed` (seção 5) |
| Volume diário de OS | Evento `ServiceOrderOpened` (seção 5) |
| Tempo médio por status | Evento `ServiceOrderStatusChanged` e `StatusChangedAt` (seções 5 e 6) |
| Erros nas integrações | Evento `IntegrationFailed` (seção 5) |

## 1. Deployment (`k8s/app.yaml`)

No template do pod:

```yaml
template:
  metadata:
    labels:
      app: webapp
      # Unified service tagging: liga métricas, traces e logs no Datadog.
      tags.datadoghq.com/env: prod            # homolog no namespace de homologação
      tags.datadoghq.com/service: repairshop-api
      tags.datadoghq.com/version: "v1.0"      # a tag da imagem
      # O Cluster Agent injeta o tracer .NET (APM) sem mudar a imagem.
      admission.datadoghq.com/enabled: "true"
    annotations:
      admission.datadoghq.com/dotnet-lib.version: "v3"
      ad.datadoghq.com/webapp.logs: '[{"source": "csharp", "service": "repairshop-api"}]'
```

No container `webapp`, além das variáveis atuais:

```yaml
- name: DD_LOGS_INJECTION          # coloca dd.trace_id e dd.span_id nos logs
  value: "true"
- name: DD_RUNTIME_METRICS_ENABLED # GC, threads e memória do .NET
  value: "true"
```

## 2. Health checks

Em `Program.cs`, com o pacote `Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore`:

```csharp
builder.Services.AddHealthChecks()
    .AddDbContextCheck<RepairShopDbContext>("database");

// Processo de pé, sem dependências: usado pelo liveness, para não reiniciar pods quando o banco cai.
app.MapHealthChecks("/health/live", new HealthCheckOptions { Predicate = _ => false });
// Processo e banco: usado pelo readiness e pelo teste de uptime do Datadog.
app.MapHealthChecks("/health");
```

Os dois endpoints são anônimos. No Deployment:

```yaml
livenessProbe:
  httpGet: { path: /health/live, port: 8080 }
  initialDelaySeconds: 20
  periodSeconds: 10
readinessProbe:
  httpGet: { path: /health, port: 8080 }
  initialDelaySeconds: 10
  periodSeconds: 10
```

## 3. Logs em JSON

Uma linha JSON por evento no stdout, com as propriedades na raiz do objeto. Com Serilog
(`Serilog.AspNetCore` e `Serilog.Formatting.Compact`):

```csharp
builder.Host.UseSerilog((context, config) => config
    .ReadFrom.Configuration(context.Configuration)
    .Enrich.FromLogContext()
    .WriteTo.Console(new RenderedCompactJsonFormatter()));

app.UseSerilogRequestLogging();
```

O agent do Datadog coleta o stdout e interpreta o JSON; com `DD_LOGS_INJECTION=true`, cada log traz o
`trace_id` da requisição, que liga o log ao trace no APM.

## 4. Correlation id

Um middleware que lê o header `X-Correlation-Id` (o API Gateway e a Lambda de autenticação enviam o
`requestId`) ou gera um novo, devolve o mesmo header na resposta e o coloca em todos os logs da
requisição:

```csharp
app.Use(async (context, next) =>
{
    var correlationId = context.Request.Headers["X-Correlation-Id"].FirstOrDefault()
        ?? Guid.NewGuid().ToString();
    context.Response.Headers["X-Correlation-Id"] = correlationId;
    using (LogContext.PushProperty("CorrelationId", correlationId))
    {
        await next();
    }
});
```

## 5. Eventos de log

Os nomes e campos abaixo são lidos pelas métricas e pelos alertas. O nome do evento vai na
propriedade `EventName`:

| `EventName` | Nível | Campos | Onde emitir |
|---|---|---|---|
| `ServiceOrderOpened` | Information | `ServiceOrderId` | Depois de criar a OS (`POST /api/ServiceOrders`) |
| `ServiceOrderStatusChanged` | Information | `ServiceOrderId`, `FromStatus`, `ToStatus`, `SecondsInPreviousStatus` | A cada mudança de status (avanço, cancelamento e as automáticas dos event handlers) |
| `ServiceOrderProcessingFailed` | Error | `ServiceOrderId` (quando houver), `Operation` | Nos `catch` do `BaseUseCase` e dos event handlers, que hoje engolem as exceções sem log |
| `IntegrationFailed` | Error | `Integration`, `StatusCode` | Nas falhas do `EmailQueueBackgroundService` (`Integration` = `SendGrid`) |

`FromStatus` e `ToStatus` usam o nome do status **sem espaços**: `Received`, `UnderDiagnosis`,
`AwaitingApproval`, `InProgress`, `Completed`, `Delivered` e `Cancelled`. No dashboard, Diagnóstico é
`UnderDiagnosis`, Execução é `InProgress` e Finalização é `Completed`.

Exemplos:

```csharp
_logger.LogInformation("{EventName}: service order {ServiceOrderId} opened",
    "ServiceOrderOpened", serviceOrder.Id);

_logger.LogInformation(
    "{EventName}: service order {ServiceOrderId} went from {FromStatus} to {ToStatus} after {SecondsInPreviousStatus}s",
    "ServiceOrderStatusChanged", order.Id, from, to, secondsInPreviousStatus);

_logger.LogError(ex, "{EventName}: {Operation} failed for service order {ServiceOrderId}",
    "ServiceOrderProcessingFailed", "AdvanceServiceOrder", orderId);

_logger.LogError("{EventName}: {Integration} answered {StatusCode}",
    "IntegrationFailed", "SendGrid", (int)response.StatusCode);
```

Não registre dados pessoais completos (CPF, e-mail) nem tokens.

## 6. Tempo em cada status

Hoje a OS só guarda `OpenedAt` e `CompletedAt`, então não dá para saber há quanto tempo ela está no
status atual. É preciso um campo `StatusChangedAt` em `ServiceOrder` (com migration), preenchido na
criação e atualizado em `AdvanceTo`. O `SecondsInPreviousStatus` do evento é
`DateTime.UtcNow - StatusChangedAt`, calculado antes de atualizar o campo. Uma tabela de histórico de
status também resolve, e serve para a melhoria da modelagem do banco que o Tech Challenge pede.

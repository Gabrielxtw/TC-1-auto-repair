# ADR-003: Observabilidade com Datadog

- **Status:** Aceita
- **Data:** 2026-12-26
- **Contexto do projeto:** Tech Challenge FIAP POSTECH SOAT, Fase 3

## Contexto

O Tech Challenge pede monitoramento com Datadog ou New Relic: latência das APIs, CPU e memória do
Kubernetes, healthchecks e uptime, alertas para falhas no processamento de ordens de serviço, logs
estruturados com correlação entre requisições e dashboards de volume diário de OS, tempo médio por
status e erros nas integrações.

## Decisão

**Ferramenta:** Datadog, com a conta do GitHub Student Developer Pack (site US5): gratuita por até dois
anos, com APM e infraestrutura para 10 hosts, 500 GB de logs e 10.000 testes de API por mês. O trial
comum dura 14 dias, o que não cobriria o desenvolvimento e a gravação do vídeo.

**Tudo como código**, no stack `observability/` do
[tc1-repairshop-infra-k8s](https://github.com/Gabrielxtw/tc1-repairshop-infra-k8s), com os providers
Terraform helm e datadog:

| Requisito | Solução |
|---|---|
| Latência das APIs | APM. O *admission controller* do Cluster Agent injeta o tracer .NET nos pods marcados, sem mudar a imagem da API. |
| CPU e memória do Kubernetes | Datadog Agent (DaemonSet, via Helm) e kube-state-metrics |
| Healthchecks e uptime | Probes do Kubernetes em `/health` e teste Synthetics a cada 5 minutos |
| Logs estruturados com correlação | Logs JSON no stdout, coletados pelo agent; `trace_id` e `CorrelationId` em cada linha |
| Métricas de negócio e alertas de falha | Eventos de log com nomes fixos, transformados em métricas pelo Datadog (log-based metrics) e monitorados |

O que a aplicação precisa emitir está no [contrato de observabilidade](../observability.md).

## Alternativas consideradas

- **New Relic:** atende aos mesmos requisitos, mas o time não tem conta com prazo suficiente e o Student
  Pack já oferece o Datadog.
- **Métricas customizadas (DogStatsD) em vez de métricas de logs:** exigem mais uma biblioteca e
  configuração no código; os eventos de log já são necessários para os logs estruturados e servem às duas
  coisas.
- **Dashboards montados só na interface:** mais rápidos de fazer, mas se perdem ao trocar de conta e não
  ficam versionados; com Terraform, recriar tudo leva um `apply`.

## Consequências

- O monitoramento sobe com um `apply`, depois do cluster, e pode ser recriado em outra conta do lab.
- As métricas de negócio dependem dos nomes dos eventos de log; renomear um evento na API exige mudar o
  stack `observability/`.
- O lab não permite criar IAM roles, então a integração AWS do Datadog (CloudWatch: RDS, API Gateway,
  Lambda) não é usada. A latência vem do APM da própria API.
- A Lambda de autenticação roda dentro da VPC sem NAT, sem saída para a internet; ela não envia dados ao
  Datadog, e seus logs ficam no CloudWatch.
- O agent ocupa memória em cada nó (t3.small, 2 GiB); os pedidos de recursos dele foram reduzidos e o
  coletor de processos foi desligado.

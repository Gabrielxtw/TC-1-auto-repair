# RFC-001: Escolha da nuvem

- **Status:** Aprovada
- **Data:** 2026-12-26
- **Contexto do projeto:** Tech Challenge FIAP POSTECH SOAT, Fase 3

## Resumo

Usar a **AWS**, por meio do **AWS Academy Learner Lab**, para toda a infraestrutura da Fase 3: cluster
Kubernetes, banco gerenciado, function serverless, API Gateway e parâmetros de configuração.

## Motivação

A Fase 3 exige, em nuvem de livre escolha: API Gateway, function serverless para autenticação, banco de
dados gerenciado, cluster Kubernetes com escalabilidade e Terraform para o provisionamento. A escolha
precisa caber no orçamento de estudantes e no prazo do Tech Challenge.

## Proposta

| Necessidade | Serviço AWS |
|---|---|
| Cluster Kubernetes com escalabilidade | Amazon EKS, com node group gerenciado e HPA (metrics-server) |
| Banco de dados gerenciado | Amazon RDS for SQL Server ([RFC-002](RFC-002-banco-de-dados-gerenciado.md)) |
| Function serverless | AWS Lambda |
| API Gateway | Amazon API Gateway |
| Configuração sensível compartilhada | AWS Systems Manager Parameter Store |
| State do Terraform | Amazon S3, com lock nativo |

O Learner Lab dá a cada aluno uma conta AWS com US$ 50 de crédito, sem cartão de crédito.

## Alternativas

- **Microsoft Azure (Azure for Students):** US$ 100 de crédito e SQL Server gerenciado nativo (Azure
  SQL). Exigiria reescrever o Terraform da Fase 2 e o time não tem experiência com a plataforma.
- **Google Cloud (free trial):** US$ 300 de crédito, mas pede cartão de crédito, e não há SQL Server
  gerenciado equivalente para o nosso caso.
- **Conta AWS pessoal (free tier):** sem as restrições do lab, mas com cobrança no cartão de cada
  aluno, e o EKS não entra no free tier.

## Riscos e restrições do Learner Lab

| Restrição | Como lidamos |
|---|---|
| Não é possível criar IAM roles | Cluster, nós e Lambda usam a `LabRole` que já existe; sem IRSA nem integração AWS do Datadog |
| Credenciais temporárias (sessões de ~4 h) | Secrets `AWS_*` atualizados a cada sessão; apply e destroy podem ser disparados à mão |
| Terraform não pode gerenciar buckets S3 | O bucket do state é criado pela AWS CLI, no próprio pipeline |
| Só `us-east-1` e `us-west-2`, instâncias pequenas | Tudo em `us-east-1`, com nós `t3.small` e RDS `db.t3.small` |
| Crédito de US$ 50 por conta | Uma única infraestrutura para homolog e prod ([ADR-002](../adr/ADR-002-ambientes-homolog-e-prod.md)); destruir o ambiente quando não estiver em uso |

## Decisão

AWS com o Learner Lab, mantendo o Terraform da Fase 2 como base, separado nos repositórios de
infraestrutura ([ADR-001](../adr/ADR-001-separacao-em-quatro-repositorios.md)).

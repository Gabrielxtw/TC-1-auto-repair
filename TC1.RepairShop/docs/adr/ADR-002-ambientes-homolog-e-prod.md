# ADR-002: Homologação e produção na mesma infraestrutura

- **Status:** Aceita
- **Data:** 2026-12-26
- **Contexto do projeto:** Tech Challenge FIAP POSTECH SOAT, Fase 3

## Contexto

O Tech Challenge pede deploy automático das branches de homologação e produção. O projeto roda no AWS
Academy Learner Lab, com crédito de US$ 50 por conta, e o maior custo é fixo: o control plane do EKS
custa cerca de US$ 0,10/h, ligado ou não. Duplicar a infraestrutura por ambiente dobraria esse custo.

## Decisão

Uma única infraestrutura atende aos dois ambientes, separados dentro dela:

| Camada | Homologação | Produção |
|---|---|---|
| Cluster EKS | namespace `homolog` | namespace `prod` |
| Banco (RDS) | banco `TC1RepairShop_homolog` | banco `TC1RepairShop_prod` |
| Connection string (SSM) | `/tc1-repairshop/homolog/db/connection-string` | `/tc1-repairshop/prod/db/connection-string` |
| Datadog | tag `env:homolog` | tag `env:prod` |

Branches, iguais nos quatro repositórios:

- `homolog` recebe as mudanças por pull request; `main` (produção) só recebe pull requests vindos da
  `homolog` (check `Only homolog into main`).
- Nas duas branches, push direto e force push são bloqueados por ruleset.
- Na aplicação e na Lambda, cada branch faz o deploy no seu ambiente.
- Nos repositórios de Terraform, como a infraestrutura é uma só, a `homolog` roda `terraform plan` (mostra
  o que vai mudar) e só a `main` aplica.

## Alternativas consideradas

- **Infraestrutura duplicada (workspaces do Terraform, um cluster e um banco por ambiente):** isolamento
  total, mas dobra o custo fixo e o tempo de provisionamento (cerca de 20 min para o EKS e outros 20
  para o RDS), o que não cabe no crédito do lab.
- **Só produção:** não atende ao requisito de homologação.

## Consequências

- O custo fica o de um ambiente só.
- Os ambientes dividem nós e instância de banco: uma carga alta em homologação pode afetar produção.
  O HPA e os limites de recursos dos pods reduzem esse risco.
- Mudanças de infraestrutura não têm um ambiente de teste próprio; o `plan` da `homolog` é a revisão
  antes do `apply` da `main`.

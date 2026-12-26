# ADR-001: Separação em quatro repositórios

- **Status:** Aceita
- **Data:** 2026-12-11
- **Contexto do projeto:** Tech Challenge FIAP POSTECH SOAT, Fase 3

## Contexto

Até a Fase 2, tudo ficava em um repositório: a API, os manifests Kubernetes e um único state
Terraform com a rede, o cluster EKS e o banco (SQL Server em uma EC2). O pipeline da aplicação rodava
`terraform apply` a cada push na `main`, então uma mudança de código também podia alterar a
infraestrutura.

A Fase 3 exige quatro repositórios, cada um com CI/CD próprio, `main` protegida e deploy automático
de homologação e produção:

1. Lambda (function serverless de autenticação).
2. Infraestrutura Kubernetes (Terraform).
3. Infraestrutura do banco de dados gerenciado (Terraform).
4. Aplicação principal executando em Kubernetes.

## Decisão

| Repositório | Conteúdo | State Terraform |
|---|---|---|
| [TC-1-auto-repair](https://github.com/Gabrielxtw/TC-1-auto-repair) | API .NET, Dockerfile e manifests Kubernetes | — |
| [tc1-repairshop-infra-k8s](https://github.com/Gabrielxtw/tc1-repairshop-infra-k8s) | VPC e cluster EKS | `tc1-repairshop/k8s.tfstate` |
| [tc1-repairshop-infra-db](https://github.com/Gabrielxtw/tc1-repairshop-infra-db) | Amazon RDS for SQL Server e connection strings | `tc1-repairshop/db.tfstate` |
| [tc1-repairshop-lambda-auth](https://github.com/Gabrielxtw/tc1-repairshop-lambda-auth) | Lambda de autenticação por CPF | a definir |

Os repositórios se integram por contratos explícitos, sem ler o código uns dos outros:

1. **Entre os states Terraform:** o infra-db lê os outputs do infra-k8s (`vpc_id`,
   `public_subnet_ids` e `cluster_security_group_id`) com `terraform_remote_state`. Os dois states
   ficam no mesmo bucket S3, com keys diferentes.
2. **Da infraestrutura para quem faz deploy:** o infra-db publica a connection string de cada
   ambiente no SSM Parameter Store (`/tc1-repairshop/<ambiente>/db/connection-string`, SecureString).
   O pipeline da aplicação e a Lambda leem esse parâmetro no deploy. O cluster é acessado pelo nome
   fixo `tc1-repairshop`.
3. **Ordem:** subir infra-k8s → infra-db → lambda-auth → aplicação, e destruir na ordem inversa.

O histórico da infraestrutura foi levado para o infra-k8s com `git subtree split`, preservando os
commits da Fase 2.

## Alternativas consideradas

- **Um repositório com uma pasta por componente:** mais simples, mas não atende ao requisito de
  quatro repositórios nem isola os pipelines.
- **O infra-db encontrar a rede por tags (data sources):** depende de nomes e tags que podem mudar
  sem aviso. Os outputs do state formam um contrato explícito e versionado.
- **O pipeline da aplicação ler o state Terraform:** acoplaria a aplicação ao Terraform e ao formato
  do state. O SSM desacopla os dois e também atende à Lambda.

## Consequências

- Cada repositório tem pipeline, permissões e histórico próprios, e uma mudança na aplicação não
  altera mais a infraestrutura.
- Renomear um output do infra-k8s, a key de um state ou um parâmetro do SSM quebra quem os consome.
  Esses nomes estão documentados nos READMEs como contrato.
- A ordem de deploy e de destroy entre os repositórios precisa ser seguida; ela está nos READMEs.
- As credenciais do Learner Lab mudam a cada sessão e precisam ser atualizadas nos secrets de cada
  repositório.

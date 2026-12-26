# Auto-repair

Sistema projetado para a gestão da oficina mecânica Auto Repair, com o objetivo de otimizar o fluxo
operacional, resolver problemas de priorização de atendimentos, controlar estoques/insumos e gerenciar
orçamentos e Ordens de Serviço (OS). Projeto do Tech Challenge da FIAP POSTECH SOAT.

## Repositórios do projeto

O projeto está dividido em quatro repositórios
([ADR-001](TC1.RepairShop/docs/adr/ADR-001-separacao-em-quatro-repositorios.md)):

| Repositório | Conteúdo |
|---|---|
| **TC-1-auto-repair** (este) | API .NET, Dockerfile e manifests Kubernetes |
| [tc1-repairshop-infra-k8s](https://github.com/Gabrielxtw/tc1-repairshop-infra-k8s) | Rede (VPC) e cluster EKS, com Terraform |
| [tc1-repairshop-infra-db](https://github.com/Gabrielxtw/tc1-repairshop-infra-db) | Banco de dados gerenciado (Amazon RDS for SQL Server), com Terraform |
| [tc1-repairshop-lambda-auth](https://github.com/Gabrielxtw/tc1-repairshop-lambda-auth) | Function serverless de autenticação por CPF |

## Escopo do sistema

O projeto visa solucionar os principais gargalos operacionais, por meio de funcionalidades que irão
apoiar nos seguintes tópicos:

- **Priorização de Atendimentos:** Organização e fila de veículos com base na capacidade produtiva;
- **Gestão de Ordens de Serviço (OS):** Acompanhamento completo do ciclo de vida das OS (Recebida, Em diagnóstico, Aguardando Aprovação, Em Execução, Finalizado, Entregue);
- **Orçamentos e Autorizações:** Geração automática dos orçamentos após o diagnóstico e aprovação direta de clientes;
- **Controle de Insumos e Estoque:** Baixa automática e controle de peças utilizadas nos serviços;
- **Registro de clientes/veículos:** Registro de veículo, cliente e serviços executados;
- **Notificações por e-mail (SendGrid):** Disparadas por eventos de domínio (orçamento criado, aprovado ou recusado, OS finalizada) e enviadas por uma fila em background.

## Objetivos da fase 2

Evoluir a aplicação da fase 1 para garantir qualidade, resiliência e escalabilidade:

- **Qualidade de código:** Clean Architecture, Clean Code e testes automatizados, com cobertura mínima de 80% verificada no CI.
- **Infraestrutura escalável:** API em Kubernetes (Amazon EKS) com Horizontal Pod Autoscaler para os horários de pico.
- **Provisionamento automatizado:** cluster e banco de dados criados com Terraform.
- **Deploy automatizado:** pipeline no GitHub Actions do build até a aplicação dos manifestos no cluster.

## Tecnologias Utilizadas

- .NET 10
- Entity Framework Core 10
- SQL Server 2022 (Amazon RDS na AWS; container no ambiente local)
- Coverlet Collector 10
- Report Generator 5.5.11
- Mediatr
- Autenticação JWT e Swagger (OpenAPI)
- SendGrid (notificações por e-mail)
- Docker e Docker Compose
- Kubernetes (Amazon EKS 1.36) com Horizontal Pod Autoscaler
- Terraform e AWS Academy Learner Lab (nos repositórios de infraestrutura)
- GitHub Actions (CI/CD)

## Documentação

A concepção da solução seguiu a abordagem de Domain-Driven Design (DDD) para mapeamento do domínio e
definição dos contextos delimitados (Bounded Contexts).

### Domain Storytelling

A oficina enfrentava desorganização no pátio, perda de prazos por falta de visibilidade da fila de
trabalho e inconsistência no controle de peças utilizadas. A solução foi desenhada para criar
rastreabilidade total desde a recepção do veículo até a entrega das chaves.

Os diagramas do Domain Storytelling, feitos no [egon.io](https://egon.io/app/), estão contidos na pasta
[`TC1.RepairShop/docs/StoryTelling`](TC1.RepairShop/docs/StoryTelling).

### Event Storming

O mapeamento do domínio foi realizado identificando os principais Domain Events, Commands e Aggregates.

Para acessar o diagrama do Event Storming basta clicar no link abaixo.

https://miro.com/app/board/uXjVH8ybQhI=/?share_link_id=708098463167

### C4

A estrutura do sistema está documentada utilizando a notação C4 Model:

- Contexto: Visão geral da interação entre Clientes, Funcionários e o Sistema da Oficina.
- Contêineres: Aplicação API .NET 10, Banco de Dados SQL Server e serviços auxiliares.
- Componentes: Divisão interna.

Para acessar o diagrama do Modelo C4 basta clicar no link abaixo.

https://miro.com/app/board/uXjVH5f85_o=/?share_link_id=444920103157

### Decisões de arquitetura (ADRs)

Ficam em [`TC1.RepairShop/docs/adr`](TC1.RepairShop/docs/adr):

- [ADR-001: Separação em quatro repositórios](TC1.RepairShop/docs/adr/ADR-001-separacao-em-quatro-repositorios.md)
- [ADR-002: Homologação e produção na mesma infraestrutura](TC1.RepairShop/docs/adr/ADR-002-ambientes-homolog-e-prod.md)
- [ADR-003: Observabilidade com Datadog](TC1.RepairShop/docs/adr/ADR-003-observabilidade-com-datadog.md)

### Decisões técnicas (RFCs)

Ficam em [`TC1.RepairShop/docs/rfc`](TC1.RepairShop/docs/rfc):

- [RFC-001: Escolha da nuvem](TC1.RepairShop/docs/rfc/RFC-001-escolha-da-nuvem.md)
- [RFC-002: Banco de dados gerenciado](TC1.RepairShop/docs/rfc/RFC-002-banco-de-dados-gerenciado.md)

### Observabilidade

O que a API precisa emitir para o monitoramento no Datadog (labels, health checks, logs JSON, eventos)
está no [contrato de observabilidade](TC1.RepairShop/docs/observability.md).

## APIs da fase 2

| Requisito | Endpoint |
|---|---|
| Abertura de OS (cliente e veículo), retornando o ID da OS | `POST /api/ServiceOrders` |
| Inclusão de serviços e peças na OS | `POST /api/ServiceOrders/AttachService` · `POST /api/ServiceOrders/AttachPart` |
| Consulta de status da OS | `GET /api/ServiceOrders/{id}` |
| Aprovação ou recusa do orçamento (notificação externa) | `PUT /api/Quotes/Approve/{id}` · `PUT /api/Quotes/Reject/{id}` |
| Listagem de OS, com filtros por status e período de abertura | `GET /api/ServiceOrders` |
| Avanço de status da OS | `PUT /api/ServiceOrders/Advance` |
| Autenticação (JWT) | `POST /api/Auth/login` |

A lista completa está no Swagger (ver [Collection das APIs](#collection-das-apis)).

## Arquitetura

### Estrutura do código (Clean Architecture)

| Projeto | Responsabilidade | Depende de |
|---|---|---|
| `TC1.RepairShop.Domain` | Entidades, regras de negócio e eventos de domínio | — |
| `TC1.RepairShop.Application` | Casos de uso, portas (interfaces) e handlers de eventos | Domain |
| `TC1.RepairShop.Infrastructure` | EF Core (SQL Server), repositórios, fila de e-mail e SendGrid | Application, Domain |
| `TC1.RepairShop.Api` | Controllers ASP.NET Core, JWT e Swagger | todos |
| `tests/` | Testes unitários e de integração | — |

### Componentes e infraestrutura provisionada

```mermaid
flowchart LR
    user([Cliente / Postman]) -->|HTTPS| apigw
    ext([Sistema externo de orçamentos]) -->|aprovação ou recusa| apigw

    subgraph aws["AWS Academy Learner Lab · us-east-1"]
        apigw["Amazon API Gateway"]
        ssm[("SSM Parameter Store<br/>connection strings")]
        subgraph vpc["VPC 10.0.0.0/16 · 2 subnets em 2 AZs"]
            lambda["Lambda de autenticação<br/>CPF → JWT"]
            lb["Load Balancer<br/>(Service do Kubernetes)"]
            subgraph eks["Amazon EKS 1.36 · nós t3.small (1 a 3)"]
                subgraph ns["namespaces homolog e prod"]
                    pods["Pods da API .NET 10"]
                    hpa[["HPA + metrics-server"]]
                end
                agent["Datadog Agent<br/>e Cluster Agent"]
            end
            db[("Amazon RDS<br/>SQL Server 2022 Express")]
        end
    end

    apigw -->|POST /auth| lambda
    apigw -->|demais rotas, com Bearer token| lb
    lb --> pods
    hpa -.->|escala por CPU/memória| pods
    lambda -->|"1433 (SG db-clients)"| db
    pods -->|"1433 (SG do cluster)"| db
    ssm -.->|lida no deploy| pods
    ssm -.->|lida no deploy| lambda
    pods -->|e-mail| sendgrid([SendGrid])
    agent -->|métricas, traces e logs| datadog([Datadog · US5])
    agent -.->|coleta| pods

    classDef pending stroke-dasharray: 5 5
    class apigw,lambda pending
```

| Componente | Repositório |
|---|---|
| VPC, EKS, metrics-server e Datadog (agent, monitores e dashboard) | [tc1-repairshop-infra-k8s](https://github.com/Gabrielxtw/tc1-repairshop-infra-k8s) |
| RDS e connection strings no SSM | [tc1-repairshop-infra-db](https://github.com/Gabrielxtw/tc1-repairshop-infra-db) |
| Lambda de autenticação e API Gateway | [tc1-repairshop-lambda-auth](https://github.com/Gabrielxtw/tc1-repairshop-lambda-auth) |
| API, manifests Kubernetes e Load Balancer (criado pelo Service) | este repositório |

Os componentes tracejados ainda estão em desenvolvimento. A infraestrutura é criada com Terraform (ver
[Infraestrutura](#infraestrutura)).

### Fluxo de deploy

```mermaid
flowchart LR
    push([Push na main]) --> build["Build<br/>dotnet build"]
    build --> test["Testes<br/>cobertura mínima 80%"]
    test --> image["Build e push<br/>da imagem Docker"]
    image --> secret["Secret da aplicação<br/>banco · JWT · SendGrid"]
    secret --> apply["kubectl apply<br/>manifestos k8s/"]
    apply --> cluster[("EKS")]

    infra(["Repositórios infra-k8s e infra-db<br/>(Terraform)"]) -->|cria| cluster
    infra -->|connection string| ssm[("SSM Parameter Store")]
    ssm -->|lida no deploy| secret

    classDef pending stroke-dasharray: 5 5
    class image pending
```

Etapas tracejadas ainda não estão implementadas.

## Executando o projeto

### Via Docker

Na pasta `TC1.RepairShop/docker` existem o `docker-compose.yml` e o `Dockerfile`.

* Pré-requisitos
  * Docker Engine e Docker Compose instalados.
* Execução
  1. Copie `TC1.RepairShop/docker/.env.example` para `TC1.RepairShop/docker/.env` e preencha os
     valores. A `SA_PASSWORD` precisa seguir a política de senha do SQL Server: 8 ou mais caracteres,
     com maiúsculas, minúsculas e números ou símbolos.
  2. Abra um terminal na raiz do repositório e execute
     `docker compose -f TC1.RepairShop/docker/docker-compose.yml up --build`.
  3. Acesse o Swagger em http://localhost:8080/swagger.

### Sem Docker

Garanta que:

- SDK do .NET 10 esteja instalado corretamente;
- A string de conexão com o SQL Server 2022 correta esteja no `TC1.RepairShop/src/TC1.RepairShop.Api/appsettings.json`;

Caso todos os tópicos estejam configurados corretamente, basta executar via sua IDE favorita ou pelo
comando `dotnet run --project TC1.RepairShop/src/TC1.RepairShop.Api`, na raiz do repositório.

Nos dois casos, a API aplica as migrations e cria o usuário administrador (`SeedAdmin`) ao iniciar.

## Deploy em Kubernetes

Manifestos em [`TC1.RepairShop/k8s`](TC1.RepairShop/k8s):

| Arquivo | Recurso |
|---|---|
| `app.yaml` | Deployment da API, com `resources` para o HPA |
| `app-service.yaml` | Service `LoadBalancer` na porta 8080 |
| `app-config.yaml` | ConfigMap com as configurações não sensíveis |
| `app-hpa.yaml` | HPA: 2 a 5 réplicas, escalando com CPU acima de 70% ou memória acima de 80% |
| `local/app-secrets.yaml` | Secret com valores de desenvolvimento (só para cluster local) |
| `local/sql.yaml`, `local/sql-service.yaml` | SQL Server dentro do cluster (só para cluster local) |

O Secret `app-secrets` guarda a connection string, a chave do JWT, a senha do admin e a chave do
SendGrid. Na AWS ele é criado pela pipeline com os valores reais, por isso a versão de desenvolvimento
fica em `local/`, fora da pasta que a pipeline aplica.

### Cluster local (Docker Desktop, kind ou minikube)

```bash
kubectl apply -f TC1.RepairShop/k8s/ -f TC1.RepairShop/k8s/local/
kubectl port-forward --address 127.0.0.1 service/dotnet-service 30100:8080   # API em http://localhost:30100/swagger
kubectl port-forward --address 127.0.0.1 service/mssql-service 30101:1433    # opcional: banco para um client SQL
```

- Se a API subir antes do SQL Server ficar pronto, as migrations não são aplicadas. Nesse caso,
  rode `kubectl rollout restart deployment/dotnet-deployment`.
- O HPA precisa do metrics-server. No minikube: `minikube addons enable metrics-server`. No Docker
  Desktop e no kind, instale o
  [metrics-server](https://github.com/kubernetes-sigs/metrics-server#installation) com o argumento
  `--kubelet-insecure-tls`.

### Amazon EKS

O deploy na AWS é feito pela pipeline (ver [CI/CD](#cicd)). Para fazer à mão, depois de provisionar
a infraestrutura (ver [Infraestrutura](#infraestrutura)), na raiz do repositório, com `JWT_SECRET`,
`SEED_ADMIN_PASSWORD` e `SENDGRID_API_KEY` definidos no terminal:

```bash
aws eks update-kubeconfig --region us-east-1 --name tc1-repairshop
CONN="$(aws ssm get-parameter --with-decryption --name /tc1-repairshop/prod/db/connection-string --query Parameter.Value --output text)"
kubectl create secret generic app-secrets \
  --from-literal=ConnectionStrings__DefaultConnection="$CONN" \
  --from-literal=Jwt__Secret="$JWT_SECRET" \
  --from-literal=SeedAdmin__Password="$SEED_ADMIN_PASSWORD" \
  --from-literal=SendGrid__ApiKey="${SENDGRID_API_KEY:-SG.not-configured}" \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f TC1.RepairShop/k8s/
kubectl rollout restart deployment/dotnet-deployment   # os pods leem o Secret só ao iniciar
kubectl get svc dotnet-service   # a API fica em http://<EXTERNAL-IP>:8080/swagger
kubectl get hpa -w               # acompanha o autoscaling durante um teste de carga
```

## Infraestrutura

A infraestrutura da AWS (AWS Academy Learner Lab) fica em dois repositórios Terraform. O README de
cada um descreve os recursos, os custos, as limitações e os passos para subir e destruir:

| Repositório | Cria |
|---|---|
| [tc1-repairshop-infra-k8s](https://github.com/Gabrielxtw/tc1-repairshop-infra-k8s) | VPC, cluster EKS 1.36 com metrics-server (para o HPA) |
| [tc1-repairshop-infra-db](https://github.com/Gabrielxtw/tc1-repairshop-infra-db) | Amazon RDS for SQL Server 2022 Express e a connection string de cada ambiente no SSM Parameter Store |

Ordem para subir: infra-k8s → infra-db → lambda-auth → esta aplicação. Para destruir, a ordem é a
inversa, começando por `kubectl delete -f TC1.RepairShop/k8s/`, que remove o Load Balancer criado
pelo Kubernetes (ele impede a exclusão da VPC). O EKS e o RDS cobram mesmo com o lab parado.

## CI/CD

| Workflow | Quando roda | O que faz |
|---|---|---|
| [`dotnet-pipeline.yml`](.github/workflows/dotnet-pipeline.yml) · *Build* | push e PR na `main` | Restore e build em Release |
| [`dotnet-pipeline.yml`](.github/workflows/dotnet-pipeline.yml) · *Testes e cobertura* | depois do build | Testes unitários e de integração; falha com menos de 80% de cobertura de linhas |
| [`dotnet-pipeline.yml`](.github/workflows/dotnet-pipeline.yml) · *Deploy* | só na `main` | Confere os secrets, lê a connection string do banco no SSM, cria o Secret da aplicação no cluster `tc1-repairshop`, aplica os manifestos e reinicia a API |

O deploy não cria infraestrutura: o cluster e o banco precisam existir antes (ver
[Infraestrutura](#infraestrutura)).

Secrets do repositório (Settings → Secrets and variables → Actions):

| Secret | Valor |
|---|---|
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` | Copiados de *AWS Details* no Learner Lab; atualize a cada sessão do lab |
| `JWT_SECRET` | Chave de assinatura dos tokens, com pelo menos 32 caracteres |
| `SEED_ADMIN_PASSWORD` | Senha do usuário admin criado na primeira subida da API |
| `SENDGRID_API_KEY` *(opcional)* | Chave do SendGrid; sem ela a API funciona, mas não envia e-mails |

Sem `JWT_SECRET` ou `SEED_ADMIN_PASSWORD`, o job de deploy falha logo no início, antes de alterar o cluster.

## Relatório de Cobertura de Código

* Pré-requisitos
  * SDK do .NET 10 esteja instalado corretamente;

Há uma ferramenta para facilitar a geração do relatório de cobertura de código, automatizando as
etapas para gerar um relatório pelo Report Generator.

Para gerar o relatório basta executar o seguinte comando na pasta `TC1.RepairShop`:
`dotnet run --project ./CoverageRunner`. O relatório HTML fica em `TC1.RepairShop/CoverageReport/`.

Para rodar só os testes, também na pasta `TC1.RepairShop`: `dotnet test TC1.RepairShop.slnx`. No
CI, a pipeline falha se a cobertura de linhas ficar abaixo de 80%.

## Collection das APIs

- **Swagger UI:** `http://<endereço-da-api>/swagger` (local: http://localhost:8080/swagger).
- **OpenAPI:** `http://<endereço-da-api>/swagger/v1/swagger.json`, que pode ser importado no Postman.
- **Collection publicada:** _pendente — adicionar o link._

Para chamar os endpoints protegidos, faça `POST /api/Auth/login` com `{"username": "...", "password": "..."}`
do `SeedAdmin` e use o token retornado no botão **Authorize** do Swagger (`Bearer <token>`).

## Vídeo demonstrativo

_Pendente — adicionar o link 
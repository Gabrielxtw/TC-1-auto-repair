# RFC-002: Banco de dados gerenciado

- **Status:** Aprovada
- **Data:** 2026-12-26
- **Contexto do projeto:** Tech Challenge FIAP POSTECH SOAT, Fase 3

## Resumo

Trocar o SQL Server que roda em container numa EC2 por um **Amazon RDS for SQL Server 2022 Express
Edition**, provisionado pelo
[tc1-repairshop-infra-db](https://github.com/Gabrielxtw/tc1-repairshop-infra-db).

## Motivação

Na Fase 2 o banco era o SQL Server 2022 Express em container, numa EC2 criada pelo Terraform. A AWS só
fornecia a máquina: instalação, atualização, backup e recuperação ficavam com a equipe. A Fase 3 exige um
**banco de dados gerenciado**, em que o provedor cuida da operação do banco.

A aplicação usa EF Core com o provider de SQL Server, com 3 migrations geradas para ele, e a Lambda de
autenticação também vai consultar o banco.

## Alternativas

| Opção | Gerenciado | Mudança na aplicação | Observações |
|---|---|---|---|
| **A. RDS for SQL Server Express** | Sim | Nenhuma | Limite de 10 GB por banco e sem Multi-AZ, o que atende ao projeto |
| B. RDS for PostgreSQL | Sim | Trocar o provider do EF Core para Npgsql e regenerar as migrations | Engine aberta, sem limite de edição |
| C. Manter o SQL Server na EC2 | Não | Nenhuma | Não atende ao requisito |
| D. Aurora Serverless (PostgreSQL ou MySQL) | Sim | Igual à B | Mais caro e mais complexo para o volume do projeto |

Na Fase 2, a leitura era de que o RDS do Learner Lab não oferecia SQL Server (um documento do lab de
2021 listava só Aurora, MySQL, PostgreSQL e MariaDB). Um relato de 2024 mostra a criação de um RDS SQL
Server no AWS Academy, o que tornou a opção A viável.

## Proposta

A opção A:

- Instância `db.t3.small`, 20 GiB gp3, privada (sem acesso público), na VPC do cluster.
- A porta 1433 só aceita conexões do security group do cluster e do grupo `db-clients` (Lambda).
- Uma instância com um banco por ambiente: `TC1RepairShop_homolog` e `TC1RepairShop_prod`, criados pela
  própria API nas migrations ([ADR-002](../adr/ADR-002-ambientes-homolog-e-prod.md)).
- A connection string de cada ambiente fica no SSM Parameter Store (SecureString), lida no deploy.
- Backup automático por 1 dia; criptografia em disco quando a edição a suporta (conferido no `plan`).
- A versão (SQL Server 2022, último minor) e a combinação de classe e disco são conferidas com a AWS no
  `terraform plan`, antes de criar qualquer recurso.

## Riscos

- **O lab negar o RDS SQL Server:** o primeiro `plan`/`apply` confirma. Plano B: opção B (PostgreSQL),
  com a troca do provider na aplicação.
- **Limites da edição Express:** 10 GB por banco e uma única zona de disponibilidade. Suficiente para o
  projeto; um ambiente real usaria a edição Standard com Multi-AZ.
- **Os dois ambientes na mesma instância:** carga em homologação afeta produção. Aceito pelo custo.

## Decisão

Opção A. A justificativa da modelagem relacional e o diagrama ER, que o Tech Challenge também pede,
ficam na documentação do modelo de dados da aplicação.

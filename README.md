<div align="center">

# Matheus Farias Scherer
### Data Engineer • Arquitetura de Dados, Pipelines ETL/ELT & Sistemas Distribuídos

[![LinkedIn](https://img.shields.io/badge/LinkedIn-scherermatheus-14151A?style=for-the-badge&logo=linkedin&logoColor=D4AF37)](https://www.linkedin.com/in/scherermatheus/)
[![GitHub](https://img.shields.io/badge/GitHub-matheusscherer-14151A?style=for-the-badge&logo=github&logoColor=D4AF37)](https://github.com/matheusscherer)

</div>

---

### Arquitetura & Engenharia de Dados

Engenheiro de Dados com capacidade de **projetar, construir e colocar em produção ecossistemas completos de dados** — da ingestão de alta volumetria e streaming até Data Warehouses particionados e APIs transacionais seguras.

- **Engenharia & Orquestração de Pipelines (ETL/ELT):** Construção de pipelines idempotentes, particionados e tolerantes a falhas em **Python**, **SQL** e **Polars/PySpark**, com tratamento de exceções, *Dead Letter Queues* (DLQ), logs estruturados e deploy via **Docker** e **GitHub Actions (CI/CD)**.
- **Arquitetura Medalhão & Data Warehousing:** Estruturação de Lakehouses em camadas (**Bronze, Silver, Gold**) e modelagem dimensional (**Star Schema**) em **PostgreSQL**, com particionamento por data e indexação otimizada para consultas analíticas de alta escala.
- **Data Quality & Governança (LGPD):** Implementação de validação rigorosa de contratos de dados, mascaramento criptográfico de PII (SHA-256) e bloqueio automático de anomalias antes da persistência na camada produtiva.
- **APIs & Backend de Dados:** Desenvolvimento de microsserviços e APIs RESTful de alta performance (**FastAPI**) com autenticação **JWT**, controle de acesso e integração entre bancos de dados e sistemas críticos.

---

### Stack Tecnológica

![Python](https://img.shields.io/badge/Python-14151A?style=flat-square&logo=python&logoColor=D4AF37)
![SQL](https://img.shields.io/badge/SQL-14151A?style=flat-square&logo=postgresql&logoColor=D4AF37)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14151A?style=flat-square&logo=postgresql&logoColor=D4AF37)
![Polars](https://img.shields.io/badge/Polars-14151A?style=flat-square&logo=polars&logoColor=D4AF37)
![FastAPI](https://img.shields.io/badge/FastAPI-14151A?style=flat-square&logo=fastapi&logoColor=D4AF37)
![Docker](https://img.shields.io/badge/Docker-14151A?style=flat-square&logo=docker&logoColor=D4AF37)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-14151A?style=flat-square&logo=githubactions&logoColor=D4AF37)
![Pytest](https://img.shields.io/badge/Pytest-14151A?style=flat-square&logo=pytest&logoColor=D4AF37)
![Git](https://img.shields.io/badge/Git-14151A?style=flat-square&logo=git&logoColor=D4AF37)

---

### Ecossistema de Projetos em Produção

| Sistema / Repositório | Arquitetura & Resolução de Problema | Tecnologias |
| :--- | :--- | :--- |
| **[bank-ledger-reconciliation-engine](https://github.com/matheusscherer/bank-ledger-reconciliation-engine)** | **Conciliação Bancária em Escala:** Motor de cruzamento transacional (PIX/TED) com particionamento PostgreSQL, Polars, Dead Letter Queue e auditoria ACID. | `Python` `Polars` `PostgreSQL` `Docker` |
| **[pipeline-etl-banco-central](https://github.com/matheusscherer/pipeline-etl-banco-central)** | **Ingestão Financeira & Medalhão:** Pipeline automatizado que extrai séries cambiais (API PTAX/BACEN), aplica saneamento na camada Silver e consolida séries históricas auditáveis em PostgreSQL (Gold). | `Python` `PostgreSQL` `ETL` `REST API` |
| **[torre-controle-dw](https://github.com/matheusscherer/torre-controle-dw)** | **Data Warehouse & Modelagem Dimensional:** Arquitetura Star Schema para consolidação de indicadores operacionais críticos, rastreamento de SLA e volumetria de alta escala. | `SQL` `Data Warehouse` `Star Schema` `ETL` |
| **[validador_dados](https://github.com/matheusscherer/validador_dados)** | **Data Quality & Governança:** Framework automatizado de validação de contratos de dados, regras de negócio e integridade de schema integrado a rotinas de CI/CD. | `Python` `Pytest` `Data Quality` `CI/CD` |
| **[api-auth-jwt](https://github.com/matheusscherer/api-auth-jwt)** | **Segurança & Backend de Dados:** API RESTful estruturada para tráfego seguro de dados corporativos com autenticação JWT, criptografia e controle granular de permissões. | `Python` `FastAPI` `JWT` `Security` |

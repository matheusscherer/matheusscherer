<div align="center">

# Matheus Farias Scherer
### Data Engineer • Arquitetura de Dados, Pipelines ETL/ELT & Sistemas Distribuídos

[![LinkedIn](https://img.shields.io/badge/LinkedIn-scherermatheus-14151A?style=for-the-badge&logo=linkedin&logoColor=D4AF37)](https://www.linkedin.com/in/scherermatheus)
[![GitHub](https://img.shields.io/badge/GitHub-matheusscherer-14151A?style=for-the-badge&logo=github&logoColor=D4AF37)](https://github.com/matheusscherer)

</div>

---

### Arquitetura & Engenharia de Dados

Engenheiro de Dados com capacidade de **projetar, construir e colocar em produção ecossistemas completos de dados** — da ingestão bruta de APIs e sistemas transacionais até Data Warehouses modelados para alta performance e APIs de consumo seguro.

- **Engenharia & Orquestração de Pipelines (ETL/ELT):** Construção de pipelines idempotentes e tolerantes a falhas em **Python** e **SQL**, com tratamento de exceções, políticas de *retry*, logs estruturados, testes automatizados (`pytest`) e deploy conteinerizado via **Docker** e **GitHub Actions (CI/CD)**.
- **Arquitetura Medalhão & Data Warehousing:** Estruturação de Data Lakes/Lakehouses em camadas (**Bronze, Silver, Gold**) e modelagem dimensional (**Star Schema / Snowflake**) em **PostgreSQL**, garantindo integridade referencial, histórico e baixa latência em consultas analíticas.
- **Data Quality & Governança:** Implementação de motores proprietários de validação de contratos de dados, bloqueio automático de anomalias de schema, tipagem e duplicidade antes da persistência na camada produtiva.
- **APIs & Backend de Dados:** Desenvolvimento de microsserviços e APIs RESTful de alta performance (**FastAPI**) com autenticação **JWT**, controle de acesso e integração entre bancos de dados e aplicações externas.

---

### Stack Tecnológica

![Python](https://img.shields.io/badge/Python-14151A?style=flat-square&logo=python&logoColor=D4AF37)
![SQL](https://img.shields.io/badge/SQL-14151A?style=flat-square&logo=postgresql&logoColor=D4AF37)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14151A?style=flat-square&logo=postgresql&logoColor=D4AF37)
![Pandas](https://img.shields.io/badge/Pandas-14151A?style=flat-square&logo=pandas&logoColor=D4AF37)
![FastAPI](https://img.shields.io/badge/FastAPI-14151A?style=flat-square&logo=fastapi&logoColor=D4AF37)
![Docker](https://img.shields.io/badge/Docker-14151A?style=flat-square&logo=docker&logoColor=D4AF37)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-14151A?style=flat-square&logo=githubactions&logoColor=D4AF37)
![Pytest](https://img.shields.io/badge/Pytest-14151A?style=flat-square&logo=pytest&logoColor=D4AF37)
![Git](https://img.shields.io/badge/Git-14151A?style=flat-square&logo=git&logoColor=D4AF37)

---

### Ecossistema de Projetos em Produção

| Sistema / Repositório | Arquitetura & Resolução de Problema | Tecnologias |
| :--- | :--- | :--- |
| **[bank-ledger-reconciliation-engine](https://github.com/matheusscherer/bank-ledger-reconciliation-engine)** | **Conciliação Bancária & Idempotência:** Motor de cruzamento transacional (PIX/TED) entre Core Bancário e Liquidação, com detecção de divergências e trilha de auditoria ACID. | `Python` `PostgreSQL` `Docker` `ACID` |
| **[pipeline-etl-banco-central](https://github.com/matheusscherer/pipeline-etl-banco-central)** | **Ingestão Financeira & Medalhão:** Pipeline automatizado que extrai séries cambiais (API PTAX/BACEN), aplica saneamento na camada Silver e consolida séries históricas auditáveis em PostgreSQL (Gold). | `Python` `PostgreSQL` `ETL` `REST API` |
| **[torre-controle-dw](https://github.com/matheusscherer/torre-controle-dw)** | **Data Warehouse & Modelagem Dimensional:** Arquitetura Star Schema para consolidação de indicadores operacionais críticos, rastreamento de SLA e volumetria de alta escala. | `SQL` `Data Warehouse` `Star Schema` `ETL` |
| **[validador_dados](https://github.com/matheusscherer/validador_dados)** | **Data Quality & Governança:** Framework automatizado de validação de contratos de dados, regras de negócio e integridade de schema integrado a rotinas de CI/CD. | `Python` `Pytest` `Data Quality` `CI/CD` |
| **[api-auth-jwt](https://github.com/matheusscherer/api-auth-jwt)** | **Segurança & Backend de Dados:** API RESTful estruturada para tráfego seguro de dados corporativos com autenticação JWT, criptografia e controle granular de permissões. | `Python` `FastAPI` `JWT` `Security` |

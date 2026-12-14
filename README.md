# Matheus Scherer

`Data Engineering` · `ETL/ELT` · `Medallion Architecture` · `Data Quality` · `Automation`

[![Python](https://img.shields.io/badge/Python-3.15-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![SQL](https://img.shields.io/badge/SQL-Analytics%20%26%20DDL-E34F26?style=for-the-badge&logo=databricks&logoColor=white)](#projetos-em-destaque)
[![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Pytest](https://img.shields.io/badge/Pytest-Automated%20Tests-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)](https://docs.pytest.org/)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/features/actions)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/scherermatheus)
[![GitHub](https://img.shields.io/badge/GitHub-matheusscherer-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/matheusscherer)

---

## Arquitetura & Resumo Técnico

Construção de pipelines de dados, validações de qualidade e fluxos de reconciliação com foco em **confiabilidade, idempotência, rastreabilidade e prevenção de erro antes de chegar ao negócio**.

```mermaid
flowchart LR
    A["Fontes: API / CSV / Ledger"] --> B["Ingestão & Contratos (Python / Pydantic)"]
    B --> C{"Validação & Qualidade"}
    C -- "Falha / Divergência" --> D["Quarentena / Logs / Auditoria"]
    C -- "Aprovado" --> E["Camadas & Reconciliação (SQL / Polars)"]
    E --> F["PostgreSQL / DW & Indicadores"]

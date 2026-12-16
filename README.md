# Matheus Scherer

**Engenheiro de Dados / Data Engineer** · Aberto a oportunidades

`Data Engineering` · `ETL/ELT` · `Medallion Architecture` · `Data Quality` · `Automation`

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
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
```

---

## Projetos em Destaque

| Projeto | Descrição | Stack Principal |
| :--- | :--- | :--- |
| [**`diagnostico-operacional-bi`**](https://github.com/matheusscherer/diagnostico-operacional-bi) | Motor de diagnóstico financeiro operacional com ingestão resiliente, quarentena de qualidade, SQL analítico (PostgreSQL/SQLite), Streamlit e relatório executivo em PDF *(dados sintéticos)*. | `Python` · `PostgreSQL` · `SQLite` · `Streamlit` · `Pytest` |
| [**`monitoramento-sla-operacional`**](https://github.com/matheusscherer/monitoramento-sla-operacional) | Torre de controle logística para monitoramento de SLA, OTIF e impacto financeiro com CTEs/Window Functions, Streamlit, testes (`pytest`) e CI *(dados simulados determinísticos)*. | `Python` · `SQL` · `Streamlit` · `Pytest` · `GitHub Actions` |
| [**`pipeline-etl-banco-central`**](https://github.com/matheusscherer/pipeline-etl-banco-central) | Pipeline ETL modular em Python consumindo a API PTAX do Banco Central (com fallback sintético offline), persistência em SQLite, testes e CI. | `Python` · `REST API` · `Pandas` · `SQLite` · `GitHub Actions` |
| [**`torre-controle-dw`**](https://github.com/matheusscherer/torre-controle-dw) | Ingestão ETL e quarentena de anomalias logísticas com views analíticas em SQLite, dashboard HTML e testes automatizados em CI *(dados sintéticos)*. | `Python` · `SQLite` · `Pandas` · `Unittest` · `GitHub Actions` |

# Matheus Scherer

### Engenharia de Dados | ETL/ELT • Arquitetura Medalhão • Data Warehouse • Qualidade de Dados • Docker

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/scherermatheus)
[![GitHub](https://img.shields.io/badge/GitHub-111111?style=for-the-badge&logo=github&logoColor=white)](https://github.com/matheusscherer)

---

## Resumo de Engenharia

Construção de pipelines de dados resilientes e governados para contextos financeiros e operacionais críticos. Foco em ingestão confiável, modelagem dimensional, qualidade de dados e entrega analítica com rastreabilidade.

* **Pipelines ETL/ELT:** Ingestão de APIs e arquivos com idempotência, tratamento de exceções, políticas de *retry*, logs estruturados e controle de falhas.
* **Arquitetura Medalhão:** Camadas **Bronze / Silver / Gold** com validação de contratos, tipagem, deduplicação e persistência relacional.
* **Data Warehouse & Modelagem:** Modelagem dimensional (*Star Schema*), granularidade clara, SLA e rastreabilidade de ponta a ponta.
* **Data Quality & Governança:** Validação de esquemas, bloqueio de anomalias, *dead letter queue* e testes automatizados em CI.
* **Infraestrutura:** Conteinerização com **Docker** e automação via **GitHub Actions (CI/CD)**.

---

## Stack Principal

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=databricks&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![REST API](https://img.shields.io/badge/REST_APIs-0F172A?style=flat-square&logo=fastapi&logoColor=white)

---

## Projetos em Destaque

| Projeto | Arquitetura & Impacto Técnico | Stack |
| :--- | :--- | :--- |
| [pipeline-etl-banco-central](https://github.com/matheusscherer/pipeline-etl-banco-central) | Ingestão automatizada da API PTAX do Banco Central, processamento em camadas (**Bronze, Silver, Gold / Medalhão**) e persistência relacional com controle de falhas. | `Python` `PostgreSQL` `ETL` `API REST` |
| [validador_dados](https://github.com/matheusscherer/validador_dados) | Motor de *Data Quality* e governança: validação de contratos e esquemas, bloqueio de anomalias, tratamento de exceções e testes automatizados em CI. | `Python` `Pytest` `Data Quality` `CI/CD` |
| [torre-controle-dw](https://github.com/matheusscherer/torre-controle-dw) | Modelagem dimensional (**Data Warehouse**) e consolidação de métricas operacionais, SLA e rastreabilidade. | `SQL` `Modelagem Dimensional` `ETL` `Analytics` |
| [mecanismo de reconciliação bancária](https://github.com/matheusscherer/bank-ledger-reconciliation-engine) | Reconciliação financeira e bancária em camadas com validação de contratos, mascaramento LGPD, idempotência e persistência/testes em PostgreSQL. | `Python` `PostgreSQL` `Idempotência` `LGPD` |

---

> *"Dados confiáveis nascem de contratos claros, pipelines idempotentes e testes que falham cedo antes de chegar ao negócio."*

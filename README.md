<div align="center">
  <h1>Matheus Farias Scherer</h1>
  <h3>Engenharia de Dados | Python • SQL • ETL/ELT • Arquitetura Medalhão • Docker</h3>

  <a href="https://www.linkedin.com/in/scherermatheus">
    <img src="https://img.shields.io/badge/LinkedIn-SchererMatheus-111111?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/matheusscherer">
    <img src="https://img.shields.io/badge/GitHub-matheusscherer-111111?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</div>

---

### Resumo de Engenharia

Engenheiro de Dados com foco na construção de **pipelines ETL/ELT resilientes, modelagem dimensional (Data Warehouse) e governança de dados** para ambientes críticos e financeiros. Experiência prática na ingestão de APIs públicas e corporativas, arquitetura em camadas (Bronze, Silver, Gold), validação rigorosa de contratos de dados e conteinerização.

* **Engenharia & Orquestração de Pipelines:** Desenvolvimento de fluxos de ingestão e transformação em **Python** e **SQL** com idempotência, tratamento de exceções, logs estruturados e execução conteinerizada via **Docker** e **CI/CD (GitHub Actions)**.
* **Arquitetura & Modelagem de Dados:** Estruturação de dados seguindo a **Arquitetura Medalhão (Bronze/Silver/Gold)** e modelagem dimensional (**Star Schema**) em bancos relacionais (**PostgreSQL**, **SQLite**) prontos para consumo analítico.
* **Data Quality & Governança:** Implementação de barreiras automatizadas de qualidade (validação de schema, tipagem, duplicidade e integridade referencial) antes da persistência na camada analítica.

---

### Stack Principal

<p>
  <img src="https://img.shields.io/badge/Python-111111?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-111111?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-111111?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-111111?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-111111?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-111111?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Actions-111111?style=for-the-badge&logo=githubactions&logoColor=white" />
</p>

---

### Arquiteturas & Projetos em Destaque

| Projeto | Arquitetura & Impacto Técnico | Stack |
| :--- | :--- | :--- |
| **[pipeline-etl-banco-central](https://github.com/matheusscherer/pipeline-etl-banco-central)** | Ingestão automatizada da API PTAX (Banco Central), processamento em camadas (**Arquitetura Medalhão**) e persistência relacional para séries históricas financeiras. | `Python` `PostgreSQL` `ETL` `REST API` |
| **[validador_dados](https://github.com/matheusscherer/validador_dados)** | Motor de **Data Quality** e governança: validação de contratos de dados, bloqueio de anomalias de schema e testes automatizados em CI. | `Python` `Pytest` `Data Quality` `CI/CD` |
| **[torre-controle-dw](https://github.com/matheusscherer/torre-controle-dw)** | Modelagem dimensional (**Data Warehouse**) e consolidação de indicadores operacionais de alta volumetria e SLA. | `SQL` `Data Modeling` `ETL` `Analytics` |
| **[Plataforma de Automação & Jobs](https://github.com/matheusscherer/-enterprise-rpa-platform-)** | Orquestração conteinerizada de rotinas críticas com controle de falhas, políticas de *retry* e auditoria de logs de execução. | `Docker` `Python` `Logs` `APIs` |

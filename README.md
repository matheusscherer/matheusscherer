# Matheus Scherer

### Engenharia de Dados e Automação | Python · SQL · ETL/ELT · Qualidade de Dados

Desenvolvo projetos de portfólio para ingestão, transformação, validação e análise de dados operacionais. Os exemplos publicados usam dados sintéticos ou fontes públicas; não representam resultados de clientes nem ROI medido.

## Projetos em destaque

| Projeto | Evidência técnica | Escopo e limites |
|---|---|---|
| [pipeline-etl-banco-central](https://github.com/matheusscherer/pipeline-etl-banco-central) | Consome a API pública PTAX, transforma dados com Pandas e grava tabelas diárias e agregações semanais em SQLite. | Pipeline demonstrativo com fonte pública; SQLite funciona como Data Warehouse simplificado neste projeto. |
| [validador_dados](https://github.com/matheusscherer/validador_dados) | Validação de arquivos CSV e regras de qualidade de dados. | Dados de exemplo sintéticos; consulte o README do repositório para regras e limitações implementadas. |
| [bank-ledger-reconciliation-engine](https://github.com/matheusscherer/bank-ledger-reconciliation-engine) | Reconcilia eventos sintéticos com Polars e persiste o ledger Gold e a quarentena no PostgreSQL. Usa pytest, Docker Compose e GitHub Actions. | Bronze e Silver estão definidos como base de schema SQL; o pipeline atual transforma esses dados em memória e não persiste nessas camadas. Documentos de pagador e IDs de transação são pseudonimizados com HMAC. É um protótipo, sem integração bancária ou certificação regulatória. |
| [sales-report-automation](https://github.com/matheusscherer/sales-report-automation) | Consolida arquivos CSV e gera métricas e relatórios, com publicação opcional no Notion. | Demonstração com arquivos de exemplo; não integra com APIs Shopify ou Mercado Livre. |

## Projetos complementares de Backend

- [api-auth-jwt](https://github.com/matheusscherer/api-auth-jwt) — autenticação JWT e refresh tokens.
- [todo-api](https://github.com/matheusscherer/todo-api) — API REST com autenticação, filtros e persistência.
- [url-shortener](https://github.com/matheusscherer/url-shortener) — redirecionamentos, métricas de cliques, PostgreSQL e cache Redis.

## Tecnologias demonstradas

- **Dados:** Python, Pandas, Polars, SQL, SQLite e PostgreSQL.
- **Engenharia:** ETL/ELT, contratos e qualidade de dados, deduplicação, idempotência e conceitos de Arquitetura Medalhão.
- **Entrega:** Docker Compose, pytest e GitHub Actions.
- **Backend complementar:** Node.js, Express, Prisma, APIs REST e Jest.

A Arquitetura Medalhão aparece em níveis diferentes entre os projetos: no pipeline Banco Central, como ETL para tabelas analíticas em SQLite; no projeto de reconciliação, Bronze e Silver existem como schema, enquanto o processamento atual é em memória e a persistência ocorre em Gold e quarentena.

## Como interpretar métricas

Métricas de dados sintéticos são demonstrações. Benchmarks devem informar volume, ambiente e comando para reprodução; não apresento dados de exemplo como resultado operacional ou economia de clientes.

## Contato

[LinkedIn](https://linkedin.com/in/scherermatheus) · [GitHub](https://github.com/matheusscherer)

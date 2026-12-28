# Energia & Clima — Data Lake Medalhão (AWS) + Estudo de Caso

> Repositório verdade do estudo de caso publicado em [camarajordan.dev](https://camarajordan.dev) (PUC Minas, Tecnologia em Banco de Dados, 2026/1).

![Prancha do projeto](./portfolio/plate.svg)

## Sobre o projeto

Data Lake em Arquitetura Medalhão na AWS que integra nove anos de dados públicos do ONS, INMET e IBGE (2016 a 2024) em camadas Bronze, Silver e Gold até o painel no Power BI.

**Stack:** Python, BigQuery, PySpark, AWS S3, AWS Glue, Amazon Athena, Apache Parquet, Power BI

## Estrutura do repositório

- `docs/`: documentação técnica e notas de auditoria dos artefatos entregues.
- `portfolio/`: contrato de sincronização automática com o portfólio `camarajordan.dev` (`case.json`, `plate.svg` e `assets/`).
- `.github/workflows/notify-portfolio.yml`: dispara atualização automática no `camarajordan-dev` sempre que `portfolio/**` muda na `main`.

## Entregáveis originais (Release `v1.0.0`)

Os binários pesados ficam anexados na **[Release v1.0.0](https://github.com/camarajordan/energia-clima-datalake-aws/releases/tag/v1.0.0)** para manter o histórico Git leve:

- `Analise-Integrada-de-Dados-Climaticos-e-Eletricos-Utilizando-Big-Data-Analytics.pdf`
- `Analise-Integrada-de-Dados-Climaticos-e-Eletricos-Utilizando-Big-Data-Analytics-3.pdf`
- `Analise-Integrada-de-Dados-Climaticos-e-Eletricos-Utilizando-Big-Data-Analytics-2.pdf`
- `Etapa-5.pbix`
- `EIXO4.pbix`
- `EIXO4.pbit`

## Aviso de privacidade

Este repositório nasce **privado** para revisão e auditoria final (LGPD e direitos autorais) antes de qualquer abertura pública.

---

**Autor:** Jordan Câmara.

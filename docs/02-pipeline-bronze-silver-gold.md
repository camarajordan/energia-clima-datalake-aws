# 02 — Pipeline Bronze, Silver e Gold (Código Real)

Documentação técnica baseada diretamente nos arquivos publicados no repositório `camarajordan/projeto-puc-energia-clima-2026`.

---

## 1. Camada Bronze (`bronze/ingestao.py`)

Bucket de destino: `projeto-puc-energia-clima-2026-v2`

### Prefixos S3 organizados em minúsculas
- `bronze/ons/` (5 datasets espelhados do bucket público `ons-aws-prod-opendata`)
- `bronze/inmet/microdados/` (arquivos anuais em Parquet de 2016 a 2024)
- `bronze/inmet/estacoes/` (`inmet_estacoes_raw.csv`)
- `bronze/diretorios_brasil/municipios/` (`diretorios_municipios_raw.csv`)
- `metadata/dicionarios/` (dicionários JSON/PDF de governança gerados/copiados automaticamente)

### Datasets do ONS espelhados (`ONS_PREFIXOS_BRONZE`)
- `dataset/dados_hidrologicos_di/`
- `dataset/carga_energia_di/`
- `dataset/geracao_usina_2_ho/`
- `dataset/capacidade-geracao/`
- `dataset/modalidade_usina/`

A função `copiar_prefixo_parquet_ons()` filtra arquivos `.parquet` com anos em `ALLOWED_YEARS = set(range(2016, 2025))`, usa paginação S3 (`get_paginator('list_objects_v2')`) e checa `arquivo_ja_existe()` para manter idempotência.

### Ingestão multi-cloud do INMET (BigQuery para S3 em memória)
Para contornar o disco restrito (1 GB) e pouca RAM do AWS CloudShell:
- Query em `basedosdados.br_inmet_bdmep.microdados` com `CAST(hora AS STRING) AS hora`.
- Conversão direta para Apache Arrow (`to_arrow()`), serialização Parquet em `io.BytesIO()` via `pyarrow.parquet.write_table()`, envio por `s3.upload_fileobj()` e liberação explícita com `del` e `gc.collect()` a cada ano.

### Dimensões auxiliares e governança
- **Estações INMET:** download comprimido `.csv.gz` da API da Base dos Dados, descompactado em memória com `gzip.decompress()`.
- **Municípios IBGE:** consulta em `basedosdados.br_bd_diretorios_brasil.municipio` gravada como CSV UTF-8 no S3.
- **Metadados:** cópia de dicionários JSON/PDF do ONS e geração de dicionários JSON para INMET e municípios a partir dos schemas.

---

## 2. Camada Silver (`silver/silver_glue.py`)

Job PySpark executado no AWS Glue com estratégia *Lean Silver* (filtro apenas das colunas necessárias logo na leitura) e processamento incremental por ano (`bronze_files_by_year()` comparado com `silver_years_exist()`).

### Principais transformações
- `cast_to_double()`: converte strings com vírgula decimal para ponto e aplica `DoubleType()`.
- `sanitize_parquet_types()`: converte colunas do tipo `TIME` para `StringType()` antes de gravar Parquet.
- `drop_all_null()`: descarta linhas totalmente nulas (`df.na.drop(how="all")`).
- `add_year_month()`: deriva as colunas `year` e `month` para particionamento.
- **Agregação diária de geração (`process_geracao`):** consolida geração horária em soma diária (`val_geracao_total_mwmed`) e contagem distinta de usinas ativas (`qtd_usinas_ativas`).
- **Agregação diária do clima (`process_inmet_microdados`):** monta timestamp UTC a partir de `data` e `hora`, converte para `America/Sao_Paulo` via `from_utc_timestamp()`, e agrega por `(id_estacao, event_date)` com soma de precipitação, médias de radiação/temperatura/vento e extremos de temperatura.
- **Escrita otimizada:** Parquet com compressão `snappy` e `spark.sql.sources.partitionOverwriteMode = dynamic`.

### Saída catalogada
- Fatos particionados por `year=/month=/`: `dados_hidrologicos_di`, `carga_energia_di`, `geracao_usina_2_ho` e `inmet/microdados`.
- Dimensões estáticas (`coalesce(1)`): `capacidade_geracao`, `modalidade_usina`, `inmet/estacoes` e `diretorios_brasil/municipios`.

---

## 3. Camada Gold (`gold/backfill_carga_historica.py` e `gold/scripts/`)

Banco no AWS Glue Data Catalog / Amazon Athena: `db_energia_clima_puc`.

### Scripts SQL (`00` a `09`)

| Script | Tabela / Papel | Particionamento |
| :--- | :--- | :--- |
| `00_create_database.sql` | Criação do database `db_energia_clima_puc` | N/A |
| `01_gold_dim_tempo.sql` | Calendário mestre via `UNION` das datas das tabelas Silver | Estática |
| `02_gold_dim_localizacao.sql` | Join entre estações INMET e municípios IBGE (UF e região) | Estática |
| `03_gold_dim_usina.sql` | Join entre `silver_capacidade_geracao` e `silver_modalidade_usina` por `ceg` | Estática |
| `04_gold_fato_clima.sql` | Clima diário por estação meteorológica | `year`, `month` |
| `05_gold_fato_geracao.sql` | Geração diária por subsistema, estado e tipo de usina | `year`, `month` |
| `06_gold_fato_hidrologia.sql` | Níveis e vazões diárias de reservatórios do ONS | `year`, `month` |
| `07_gold_fato_carga.sql` | Carga energética diária por subsistema | `year`, `month` |
| `08_gold_fato_eficiencia_hidro.sql` | Produtividade hídrica (`eficiencia_mwmed_por_m3s`) por subsistema e dia | `year`, `month` |
| `09_gold_bridge_clima_geracao.sql` | Tabela analítica pivotando geração eólica, solar, hidrelétrica e térmica junto ao clima e à carga | `year`, `month` |

### Estratégia de Backfill (`Subquery Wrapper`)
O Amazon Athena impõe limite de 100 partições criadas simultaneamente em uma única instrução `CTAS`. Para carregar 2016 a 2024 (108 meses), o script `gold/backfill_carga_historica.py`:
1. Executa `DROP TABLE IF EXISTS`.
2. Injeta `WHERE year = '2016'` envolvendo a query em subquery (`CREATE TABLE ... AS SELECT * FROM (...) AS subq WHERE year = '2016'`).
3. Executa `INSERT INTO <tabela> SELECT * FROM (...) AS subq WHERE year = '<ano>'` para cada ano de 2017 a 2024.

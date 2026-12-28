# Energia & Clima: Data Lake Medalhão (AWS)

> **Versão consolidada** (espelha o artigo publicado no `camarajordan.dev`, fiel à entrega de 2026/1).
> **Contexto:** Projeto acadêmico desenvolvido em equipe na PUC Minas (Tecnologia em Banco de Dados, Eixo 4, 2026/1).

---

## 1) Por que cruzar clima e operação elétrica na AWS?

No quarto eixo de Tecnologia em Banco de Dados na PUC Minas (2026/1), nossa equipe precisava construir uma arquitetura de Big Data Analytics em nuvem usando dados públicos reais. Escolhemos o setor elétrico brasileiro e colocamos o Operador Nacional do Sistema Elétrico (ONS) como cliente fictício para responder a uma pergunta prática: como o desempenho dos reservatórios, as vazões e as variáveis climáticas influenciam a geração e a demanda de energia no país?

Embora o planejamento inicial citasse cinco anos (2020 a 2024), o pipeline consolidado integrou nove anos de séries públicas do ONS, INMET e IBGE (2016 a 2024). Coleta em tempo real e modelagem preditiva ficaram fora desta entrega; os modelos de previsão de carga entraram na etapa seguinte, no Eixo 5.

> **Imagem (largura total):** `assets/energia-clima-dashboard-bigdata.png`

---

## 2) Ingestão multi-cloud na Bronze e limpeza Lean Silver no AWS Glue

*(Layout 2 colunas: texto e arquitetura à esquerda, código PySpark real à direita.)*

Organizamos o bucket no Amazon S3 em camadas (`bronze/`, `silver/`, `gold/`) e separamos uma pasta `metadata/dicionarios/` para os dicionários oficiais das fontes. Na ingestão (`bronze/ingestao.py`), espelhamos cinco conjuntos Parquet do bucket público do ONS direto entre buckets S3 e trouxemos os diretórios municipais do IBGE e o inventário de estações meteorológicas.

Para os microdados horários do INMET, evitamos os cabeçalhos ruidosos dos CSVs originais consumindo a tabela tratada no Google BigQuery (`basedosdados.br_inmet_bdmep.microdados`). Como o AWS CloudShell tem apenas 1 GB de disco local e pouca RAM, o script lê cada ano via Apache Arrow em memória (`to_arrow()`), grava em `io.BytesIO()`, envia direto ao S3 e chama `gc.collect()` antes do próximo ciclo.

> **Diagrama (coluna esquerda):** `assets/energia-clima-arquitetura-medalhao.png`

Na camada Silver, o job PySpark `silver/silver_glue.py` adota o conceito Lean Silver: filtra só as colunas úteis, converte vírgula decimal para ponto, transforma `TIME` em `STRING`, ajusta UTC para `America/Sao_Paulo` e agrega os registros horários para diários em Parquet Snappy particionado por `year` e `month`. O job `bronze_to_silver` rodou em 2 minutos e 18 segundos (pico de 22% de CPU e 11% de memória), seguido pelo `Crawler_Silver`.

```python
# silver/silver_glue.py (trecho)
# Constrói timestamp local a partir de data + hora (UTC)
data_col = F.to_date(F.col("data").cast("string"))
hora_str = F.regexp_replace(F.col("hora").cast("string"), r"\s*UTC\s*", "")
hora_ts  = F.to_timestamp(
    F.concat_ws(" ", F.date_format(data_col, "yyyy-MM-dd"), hora_str),
    "yyyy-MM-dd HH:mm:ss",
)

df = (
    df.withColumn("event_timestamp_utc", hora_ts)
      .withColumn("event_timestamp_local", F.from_utc_timestamp("event_timestamp_utc", TIMEZONE))
      .withColumn("event_date", F.to_date("event_timestamp_local"))
)

df = (
    df.filter(F.col("event_timestamp_local").isNotNull())
      .groupBy("id_estacao", "event_date")
      .agg(
          F.sum("precipitacao_total").alias("precipitacao_total"),
          F.avg("radiacao_global").alias("radiacao_global"),
          F.avg("temperatura_bulbo_hora").alias("temperatura_media"),
          F.max("temperatura_bulbo_hora").alias("temperatura_maxima"),
          F.min("temperatura_bulbo_hora").alias("temperatura_minima"),
          F.avg("vento_velocidade").alias("vento_velocidade_media"),
      )
      .withColumn("timezone", F.lit(TIMEZONE))
)
```

---

## 3) Constelação de fatos na Gold e backfill anual no Athena

*(Layout 2 colunas: texto, bullets e print do Athena à esquerda, SQL real à direita; modelo semântico em largura total abaixo.)*

Na camada Gold (`db_energia_clima_puc`), modelamos uma Constelação de Fatos no Amazon Athena com três dimensões (`gold_dim_tempo`, `gold_dim_localizacao` e `gold_dim_usina`), quatro fatos operacionais e climáticos (`gold_fato_clima`, `gold_fato_geracao`, `gold_fato_hidrologia` e `gold_fato_carga`) e duas tabelas analíticas avançadas: `gold_fato_eficiencia_hidro` e `gold_bridge_clima_geracao`, que pivota geração eólica, solar, hidrelétrica e térmica por estado.

- **Limite de 100 partições:** como nove anos mensais somam 108 partições, o Athena recusa criar todas de uma só vez em um único CTAS.
- **Padrão Subquery Wrapper:** o script `gold/backfill_carga_historica.py` cria cada tabela fato com `CTAS` filtrado em 2016 e depois executa `INSERT INTO` iterativos para cada ano de 2017 a 2024.
- **Leitura rápida:** com Parquet Snappy particionado, as consultas sobre os nove anos rodaram entre 1,0 e 5,6 segundos no editor do Athena.

> **Imagem (coluna esquerda):** `assets/energia-clima-athena-queries.png`

```sql
-- gold/scripts/08_gold_fato_eficiencia_hidro.sql (trecho)
CREATE TABLE db_energia_clima_puc.gold_fato_eficiencia_hidro
WITH (
    format              = 'PARQUET',
    parquet_compression = 'SNAPPY',
    external_location   = 's3://projeto-puc-energia-clima-2026-v2/gold/fato_eficiencia_hidro/',
    partitioned_by      = ARRAY['year', 'month']
) AS
SELECT
    h.event_date,
    h.nom_subsistema,
    h.val_vazaoturbinada_total,
    h.val_vazaoafluente_total,
    h.val_vazaodefluente_total,
    h.val_volumeutilcon_medio,
    g.val_geracao_hidro_mwmed,
    CASE
        WHEN h.val_vazaoturbinada_total > 0
        THEN g.val_geracao_hidro_mwmed / h.val_vazaoturbinada_total
        ELSE NULL
    END AS eficiencia_mwmed_por_m3s,
    h.year,
    h.month
FROM hidrologia_agregada h
LEFT JOIN geracao_hidro g
    ON  h.event_date     = g.event_date
    AND h.nom_subsistema = g.nom_subsistema;
```

> **Imagem (largura total):** `assets/energia-clima-modelo-powerbi.png`

---

## 4) Observabilidade, custos na nuvem e leitura no Power BI

*(Layout 2 colunas: texto e bullets à esquerda, painel de faturamento AWS à direita.)*

Acompanhamos o comportamento do Data Lake pelo Amazon CloudWatch. Ao final das cargas, o bucket S3 reunia cerca de 19.240 objetos (aproximadamente 11,06 GB) e o custo total do mês analisado foi de US$ 4,52. A maior parte da despesa ficou concentrada no AWS Glue e no CloudWatch durante a fase de desenvolvimento, enquanto S3 e Athena tiveram impacto marginal.

Com a Gold pronta, conectamos o Power BI via conector ODBC do Amazon Athena (`AthenaPUC`). O arquivo `t1_17192419_Etapa 5.pbix` traz uma capa (`Principal`) e o painel `Geral` em 1280 × 720 organizado em quatro leituras diretas:

- **Cartões e filtros no topo:** Carga Total (221,19 Mi), Temperatura Média (23,75 °C) e Velocidade Média do Vento (1,95 km/h), com segmentadores de período (01/02/2016 a 30/09/2024) e Estado/Subsistema.
- **Carga e temperatura ao longo do tempo:** série anual mostrando crescimento gradual da demanda elétrica nos anos recentes com temperatura média relativamente estável.
- **Aporte e balanço hídrico:** alta do aporte hídrico entre 2021 e 2023 (pico de 60 Mi em 2023) e saldo negativo expressivo no balanço hídrico em 2022 (-2838 Mil).
- **Tabela regional:** comparação de radiação solar, vento e temperaturas mínima, média e máxima entre regiões, destacando o potencial fotovoltaico do Nordeste.

> **Imagem (coluna direita):** `assets/energia-clima-finops-aws.png`

---

## 5) Próximos passos

A entrega original de 2026/1 está preservada aqui e a camada Gold construída neste projeto já serviu como base direta para a frente de Machine Learning do Eixo 5 (`Energia & Clima: Modelagem Preditiva`). Como desdobramentos naturais, mapeamos:

- Reaproveitar a camada Gold em novos modelos preditivos além da carga diária, incluindo geração hidrelétrica e reservatórios.
- Automatizar a ingestão incremental para incorporar dados posteriores a 2024 sem reprocessar todo o histórico.
- Publicar uma versão interativa do painel Power BI em ambiente dedicado de demonstração.

### Embed Power BI (espaço reservado)
Espaço reservado para o futuro embed sob demanda via *Publish to web* (Microsoft 365 E5 Developer). Enquanto a publicação interativa não está ativa, os arquivos originais `t1_17192419_Etapa 5.pbix`, `EIXO4.pbix` e `EIXO4.pbit` seguem disponíveis na seção de downloads.

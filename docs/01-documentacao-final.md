# 01 — Documentação Final (Etapa 5, 27 páginas)

Síntese fiel do relatório `t1_17192416_Análise Integrada de Dados Climáticos e Elétricos Utilizando Big Data Analytics.pdf` entregue no Eixo 4 da PUC Minas (2026/1).

---

## Identificação

- **Projeto:** Análise Integrada de Dados Climáticos e Elétricos Utilizando Big Data Analytics
- **Curso:** Tecnologia em Banco de Dados (PUC Minas, Eixo 4, Turma 01, 2026/1)
- **Orientador:** Prof. Marco Paulo Soares Gomes
- **Integrantes:** Dayane Martins de Brito, Jordan Machado Camara, Luiz Augusto dos Santos Junior, Samuel Natã de Oliveira Moura e Victor Henrique Gonçalves do Nascimento
- **Repositório:** https://github.com/camarajordan/projeto-puc-energia-clima-2026

---

## Etapa 1: Motivação, Problema e Recorte

### Motivação
1. **Aderência aos Vs do Big Data (Volume, Velocidade e Variedade):** séries temporais públicas em alta frequência do ONS e do INMET em diferentes formatos (JSON, CSV, Parquet e APIs REST).
2. **Relevância socioeconômica:** matriz elétrica brasileira fortemente dependente de fontes renováveis (hidrelétrica, eólica e solar), sensíveis a vento, radiação solar, chuva e temperatura.
3. **Desafio técnico de integração:** conciliar granularidades temporais e espaciais diferentes entre estações meteorológicas, municípios, usinas e subsistemas elétricos.

### Cliente fictício e questão central
- **Cliente fictício:** Operador Nacional do Sistema Elétrico (ONS).
- **Pergunta central:** *"Como o desempenho operacional dos reservatórios e usinas hidrelétricas impactam a eficiência da geração de energia no sistema elétrico brasileiro, e de que forma a análise desses dados pode apoiar decisões mais eficazes na gestão dos recursos hídricos?"*

### Recorte temporal
- Na proposta inicial (Etapa 1), o recorte previsto era de **2020 a 2024** (cinco anos).
- Na implementação efetiva do pipeline (Etapas 2 e 5), a série foi consolidada para **2016 a 2024** (nove anos completos de histórico).

---

## Etapa 2: Arquitetura Medalhão na AWS

### Desenho do pipeline (Figura 1)
- Fontes: ONS (geração, carga, hidrologia, capacidade e modalidade) e INMET (microdados climáticos e estações), além da base municipal do IBGE.
- Processamento e orquestração: scripts Python no AWS CloudShell + job PySpark no AWS Glue.
- Armazenamento: Data Lake no Amazon S3 estruturado em `/bronze/`, `/silver/`, `/gold/` e `/metadata/dicionarios/`.
- Camada analítica: Amazon Athena (SQL serverless sobre Parquet Snappy).
- Consumo: Microsoft Power BI conectado via ODBC do Athena.

### Estratégia de ingestão na Bronze
- **ONS:** cópia direta S3 para S3 a partir do bucket público `ons-aws-prod-opendata`, preservando arquivos Parquet.
- **INMET (microdados):** consumo multi-cloud via Google BigQuery (`basedosdados.br_inmet_bdmep.microdados`) para evitar cabeçalhos ruidosos dos CSVs originais.
- **IBGE e estações:** consumo dos diretórios municipais e inventário de estações, com fallback de download comprimido (`.csv.gz`).
- **Contornos de ambiente acadêmico:** *In-Memory Streaming* com Apache Arrow para evitar escrita em disco local, `gc.collect()` a cada ciclo anual para evitar encerramento por falta de RAM (`Killed`) e checagem de idempotência antes de reenviar arquivos já existentes.

### Transformação Lean Silver no AWS Glue
- Job PySpark `bronze_to_silver` + catalogação automática pelo `Crawler_Silver`.
- Remoção de linhas integralmente nulas e conversão de vírgula decimal para ponto.
- Conversão de tipos incompatíveis do BigQuery (como `TIME`) para `STRING`.
- Conversão de fuso horário de UTC para `America/Sao_Paulo` e agregação diária dos microdados climáticos (soma para precipitação; média para temperatura, vento e radiação).
- Escrita em Parquet com compressão Snappy e particionamento por `year` e `month`.

### Modelagem e consulta na Gold (Amazon Athena)
- Paradigma de **Constelação de Fatos** complementado por tabela analítica desnormalizada (`gold_bridge_clima_geracao`).
- Dimensões: `gold_dim_tempo`, `gold_dim_localizacao` e `gold_dim_usina`.
- Fatos: `gold_fato_clima`, `gold_fato_geracao`, `gold_fato_hidrologia` e `gold_fato_carga`.
- Tabelas analíticas avançadas: `gold_fato_eficiencia_hidro` e `gold_bridge_clima_geracao`.
- Carga histórica via script Python de backfill (`CTAS` de 2016 + `INSERT INTO` iterativos até 2024) usando o padrão *Subquery Wrapper* para respeitar o limite de 100 partições simultâneas do Athena.

---

## Observabilidade, Monitoramento e FinOps (CloudWatch)

- **AWS Glue (`bronze_to_silver`):** duração total de **2 minutos e 18 segundos**, com utilização de memória estabilizada em cerca de **11%** e pico de CPU de **22%**.
- **Amazon S3:** cerca de **19.240 objetos** (média registrada de ~11,06 GB no CloudWatch) decorrentes do particionamento por `year` e `month`.
- **Amazon Athena:** consultas sobre a série histórica de nove anos executadas entre **1,0 e 5,6 segundos**.
- **FinOps (custo total analisado):** **US$ 4,52** no mês analisado (previsão de US$ 4,54), com maior parcela concentrada em **AWS Glue e CloudWatch** (desenvolvimento e métricas) e custos marginais em **S3 e Athena**.

---

## Etapa 5: Power BI, Insights e Conclusão

### Integração e justificativa do painel
- Power BI conectado diretamente às tabelas da camada Gold no Athena, sem transformações pesadas adicionais.
- Cartões globais: Carga Total, Temperatura Média e Velocidade Média do Vento.
- Série anual combinada de carga e temperatura média, gráfico de área de aporte hídrico, gráfico de colunas de balanço hídrico e tabela regional (radiação solar, vento e temperaturas mínima, média e máxima).

### Principais insights registrados na entrega
- A temperatura média permaneceu relativamente estável ao longo da série, enquanto a carga total cresceu gradualmente nos anos mais recentes.
- O aporte hídrico cresceu entre 2021 e 2023, atingindo pico em 2023.
- O balanço hídrico apresentou saldo negativo expressivo em 2022, indicando maior pressão operacional sobre os reservatórios.
- O Nordeste concentrou altos níveis de radiação solar e temperatura média, reforçando o potencial fotovoltaico regional, enquanto a velocidade média do vento variou entre as regiões.

### Conclusão final
O projeto consolidou o pipeline ponta a ponta na AWS, do dado bruto ao painel executivo, deixando uma base dimensional pronta para expansão em análises preditivas futuras (implementadas na sequência no Eixo 5).

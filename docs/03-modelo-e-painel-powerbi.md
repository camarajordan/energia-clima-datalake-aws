# 03 — Modelo Semântico e Painel Power BI

Inspeção estrutural fiel dos três arquivos Power BI preservados em `downloads/2026-1/`.

---

## Arquivos Analisados

| Arquivo | Tamanho | Conteúdo |
| :--- | :--- | :--- |
| `t1_17192419_Etapa 5.pbix` | 76.488.852 bytes | Relatório final com 2 páginas (`Principal` e `Geral`), tabela `##Medidas` e visuais completos |
| `EIXO4.pbix` | 67.609.318 bytes | Modelo base conectado ao Athena com página vazia (`Page 1`, 0 visuais) |
| `EIXO4.pbit` | 22.837 bytes | Template com `DataModelSchema` completo em JSON e expressões Power Query M |

---

## Conexão Power Query M (`EIXO4.pbit`)

As nove tabelas da camada Gold são importadas diretamente do Amazon Athena via ODBC (`AthenaPUC`):

```powerquery
let
  Source = AmazonAthena.Databases("AthenaPUC", null, []),
  #"Navigation 1" = Source{[Name = "AwsDataCatalog", Kind = "Database"]}[Data],
  #"Navigation 2" = #"Navigation 1"{[Name = "db_energia_clima_puc", Kind = "Schema"]}[Data]
in
  #"Navigation 2"
```

---

## Tabelas do Modelo Dimensional

1. `gold_dim_tempo` (9 colunas): `event_date`, `ano`, `trimestre`, `mes`, `nome_mes`, `dia`, `dia_semana_numero`, `nome_dia_semana`, `fim_de_semana`.
2. `gold_dim_localizacao` (11 colunas): `id_estacao`, `id_municipio`, `estacao`, `data_fundacao`, `latitude`, `longitude`, `altitude`, `nome_municipio`, `sigla_uf`, `nome_uf`, `nome_regiao`.
3. `gold_dim_usina` (14 colunas): `id_subsistema`, `nom_subsistema`, `id_estado`, `nom_estado`, `nom_tipousina`, `nom_usina`, `ceg`, `id_ons`, `nom_modalidadeoperacao`, `val_potenciaefetiva`, `val_potenciaautorizada`, `dat_entradaoperacao`, `dat_desativacao`, `sts_aneel`.
4. `gold_fato_clima` (11 colunas): precipitação, radiação global, temperaturas média/máxima/mínima e velocidade média do vento.
5. `gold_fato_geracao` (10 colunas): `val_geracao_total_mwmed` e `qtd_usinas_ativas`.
6. `gold_fato_hidrologia` (25 colunas): níveis de montante/jusante, volume útil e vazões do dicionário ONS.
7. `gold_fato_carga` (6 colunas): `val_cargaenergiamwmed` por subsistema e data.
8. `gold_fato_eficiencia_hidro` (10 colunas): vazões agregadas, geração hidrelétrica e `eficiencia_mwmed_por_m3s`.
9. `gold_bridge_clima_geracao` (23 colunas): visão desnormalizada unindo clima diário, geração pivotada por fonte e carga.
10. `##Medidas` (presente em `Etapa 5.pbix`): tabela dedicada às medidas exibidas nos cartões e gráficos.

---

## Páginas e Visuais (`t1_17192419_Etapa 5.pbix`, 1280 × 720)

### Página 1: `Principal` (2 elementos)
- Imagem de capa temática (`Análise Integrada de Dados Climáticos e Elétricos Utilizando Big Data Analytics`).
- Botão de navegação `INICIAR` levando à página `Geral`.

### Página 2: `Geral` (11 elementos)
- **Botão `VOLTAR`** para retorno à capa.
- **3 cartões de KPI:**
  - `Carga Total`: `221,19 Mi`
  - `Temperatura Média (C°)`: `23,75`
  - `Velocidade Média Vento`: `1,95`
- **2 segmentadores (slicers):**
  - `Data` (intervalo de `01/02/2016` a `30/09/2024`, em `gold_bridge_clima_geracao.event_date`)
  - `Estado, Subsistema` (`gold_dim_usina.nom_estado` e `gold_dim_usina.id_subsistema`)
- **Gráfico de linhas (`Vazão Afluente por Temperatura Média`):** combina `Carga Total` e `Temperatura Média` ao longo dos anos (2016 a 2024).
- **Gráfico de área (`Aporte Hidrico`):** série anual de 2016 a 2024, com vale em 2021 (`46 Mi`) e pico em 2023 (`60 Mi`).
- **Gráfico de colunas (`Balanco Hidrico`):** comparação anual com destaque para o saldo negativo de `-2838 Mil` em 2022.
- **Tabela regional (`tableEx`):** `nome_regiao`, `Radiação Solar`, `Velocidade Média Vento`, `Temperatura Mínima`, `Temperatura Média` e `Temperatura Máxima`.

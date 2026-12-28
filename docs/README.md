# Energia & Clima: Data Lake Medalhão (AWS)

> **Status:** Estudo de caso implementado no portfólio (`scripts/app.js` e prancha `001` em `index.html`). Artigo consolidado em [`POST_ESTUDO_DE_CASO.md`](./POST_ESTUDO_DE_CASO.md).
> **Origem:** Projeto acadêmico desenvolvido em equipe na PUC Minas (Curso de Tecnologia em Banco de Dados, Eixo 4, 2026/1).

---

## Metadados do Projeto

| Campo | Valor |
| :--- | :--- |
| **ID no portfólio** | `energia-datalake` |
| **Título** | Energia & Clima — Data Lake Medalhão (AWS) + Estudo de Caso |
| **Período** | `2026/1` (Eixo 4: Desenvolvimento de um Projeto de Big Data Analytics, PUC Minas) |
| **Área** | `Big Data Analytics & AWS` |
| **Stack** | `Python, BigQuery, PySpark, AWS S3, AWS Glue, Amazon Athena, Apache Parquet, Power BI` |
| **Status** | Concluído (entregue em 2026/1) |
| **Orientação** | Prof. Marco Paulo Soares Gomes |
| **Equipe** | Dayane Martins de Brito, Jordan Machado Camara, Luiz Augusto dos Santos Junior, Samuel Natã de Oliveira Moura e Victor Henrique Gonçalves do Nascimento |
| **Tipo de dados** | 100% públicos (ONS, INMET via Base dos Dados/BigQuery e IBGE) |
| **Repositório público** | https://github.com/camarajordan/projeto-puc-energia-clima-2026 |

---

## Arquivos-Fonte Originais (somente referência, sem cópia binária)

Nenhum arquivo binário (`.pdf`, `.pbix`, `.pbit`, `.png`) foi copiado para esta pasta. Todos permanecem nos caminhos originais abaixo:

| Artefato | Caminho relativo no repositório | Tamanho | Papel no projeto |
| :--- | :--- | :--- | :--- |
| **Documentação final (Etapa 5)** | `downloads/2026-1/259508_eixo_4_projeto_desenvolvimento_de_um_projeto_de_big_data_analytics_turma_01_2026/1282641_entrega_da_tarefa_da_etapa_5/t1_17192416_Análise Integrada de Dados Climáticos e Elétricos Utilizando Big Data Analytics.pdf` | 3.416.050 bytes (27 págs.) | Relatório executivo e técnico consolidando Etapas 1, 2 e 5 |
| **Dashboard Power BI (Etapa 5)** | `downloads/2026-1/259508_eixo_4_projeto_desenvolvimento_de_um_projeto_de_big_data_analytics_turma_01_2026/1282641_entrega_da_tarefa_da_etapa_5/t1_17192419_Etapa 5.pbix` | 76.488.852 bytes | Relatório com 2 páginas (`Principal` e `Geral`), tabela `##Medidas` e 9 tabelas da Gold |
| **PBIX adicional** | `downloads/2026-1/Arquivos locais/EIXO4.pbix` | 67.609.318 bytes | Modelo base conectado ao Athena sem os visuais finais da página `Geral` |
| **Template Power BI** | `downloads/2026-1/Arquivos locais/EIXO4.pbit` | 22.837 bytes | Esquema Power Query M e relacionamentos base (`AthenaPUC`) |
| **Entrega intermediária (Etapa 3)** | `downloads/2026-1/259508_eixo_4_projeto_desenvolvimento_de_um_projeto_de_big_data_analytics_turma_01_2026/1282633_entrega_da_tarefa_da_etapa_3/t1_16777591_Análise Integrada de Dados Climáticos e Elétricos Utilizando Big Data Analytics.pdf` | 989.490 bytes | Evolução intermediária do relatório |
| **Entrega intermediária (Etapa 4)** | `downloads/2026-1/259508_eixo_4_projeto_desenvolvimento_de_um_projeto_de_big_data_analytics_turma_01_2026/1282639_entrega_da_tarefa_da_etapa_4/t1_17004422_Análise Integrada de Dados Climáticos e Elétricos Utilizando Big Data Analytics (3).pdf` | 1.193.159 bytes | Evolução intermediária do relatório |

---

## Imagens Publicadas em `assets/`

| Arquivo | Origem | Uso no estudo de caso |
| :--- | :--- | :--- |
| `assets/energia-clima-dashboard-bigdata.png` | Captura do dashboard entregue (`Etapa 5.pbix`, página `Geral`) | Abertura em largura total (seção 1) |
| `assets/energia-clima-arquitetura-medalhao.png` | Recorte da Figura 1 (pág. 8 do PDF final) | Coluna esquerda (seção 2) |
| `assets/energia-clima-athena-queries.png` | Recorte da Figura 9/10 (pág. 19 do PDF final) | Coluna esquerda (seção 3) |
| `assets/energia-clima-modelo-powerbi.png` | Captura do modelo semântico Gold no Power BI (Figura 14) | Largura total (seção 3) |
| `assets/energia-clima-finops-aws.png` | Recorte da Figura 11 (pág. 20 do PDF final) | Coluna direita (seção 4) |

---

## Documentos desta Pasta

1. [`01-documentacao-final.md`](./01-documentacao-final.md): síntese estruturada e fiel do PDF da Etapa 5 (27 páginas).
2. [`02-pipeline-bronze-silver-gold.md`](./02-pipeline-bronze-silver-gold.md): arquitetura técnica e código real de ingestão Bronze, transformação Silver no AWS Glue e camada Gold no Amazon Athena.
3. [`03-modelo-e-painel-powerbi.md`](./03-modelo-e-painel-powerbi.md): estrutura dos arquivos `.pbix` e `.pbit`, conexão `AthenaPUC`, páginas e visuais entregues.
4. [`PLANO_NARRATIVA.md`](./PLANO_NARRATIVA.md): estrutura editorial das 5 seções, alternância de layout, recortes visuais, blocos `<pre><code>` e espaço reservado para embed.
5. [`POST_ESTUDO_DE_CASO.md`](./POST_ESTUDO_DE_CASO.md): texto consolidado do artigo publicado em `scripts/app.js`.

# Plano de Narrativa — Energia & Clima (Data Lake Medalhão AWS)

Estrutura editorial seguindo a skill `narrativa-case-dados`: fluxo natural de artigo (estilo Valerie Junk), fiel à entrega original de 2026/1, zero ponto mediano (U+00B7), sem SVGs artificiais e com alternância entre blocos de 2 colunas e imagens em largura total.

---

## Estrutura das 5 Seções

| Seção | Título | Layout | Mídia / Código |
| :--- | :--- | :--- | :--- |
| `sec-abertura` | `1) Por que cruzar clima e operação elétrica na AWS?` | Texto + imagem em largura total | `assets/energia-clima-dashboard-bigdata.png` |
| `sec-bronze-silver` | `2) Ingestão multi-cloud na Bronze e limpeza Lean Silver no AWS Glue` | 2 colunas (`lado.codigo`) | Esquerda: `assets/energia-clima-arquitetura-medalhao.png`; Direita: trecho real de `silver/silver_glue.py` |
| `sec-gold-athena` | `3) Constelação de fatos na Gold e backfill anual no Athena` | 2 colunas (`lado.codigo`) + imagem em largura total | Esquerda: `assets/energia-clima-athena-queries.png`; Direita: trecho real de `gold/scripts/08_gold_fato_eficiencia_hidro.sql`; Largura total: `assets/energia-clima-modelo-powerbi.png` |
| `sec-observabilidade-painel` | `4) Observabilidade, custos na nuvem e leitura no Power BI` | 2 colunas (`lado.figuras`) | Direita: `assets/energia-clima-finops-aws.png` |
| `sec-proximos-passos` | `5) Próximos passos` | Texto + bullets + espaço reservado para embed | `embedPowerBI` (`url: null`, Microsoft 365 E5 Developer) |

---

## Regras Verificadas

- **Fidelidade ao original:** descreve a arquitetura e os visuais entregues em 2026/1 sem tom de auditoria nem recálculos externos.
- **Zero ponto mediano (U+00B7):** nenhum ponto mediano em títulos, parágrafos, legendas, metadados ou arquivos Markdown.
- **Código real:** trechos copiados diretamente de `silver/silver_glue.py` e `gold/scripts/08_gold_fato_eficiencia_hidro.sql` do repositório público `camarajordan/projeto-puc-energia-clima-2026`.
- **Embed futuro:** bloco reservado para *Publish to web* via Microsoft 365 E5 Developer, mantendo os arquivos originais `t1_17192419_Etapa 5.pbix`, `EIXO4.pbix` e `EIXO4.pbit` na seção de downloads.

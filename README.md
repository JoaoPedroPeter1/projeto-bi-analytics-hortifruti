# Projeto em Business Intelligence e Analytics — Otimização de Estoque e Previsão de Demanda em Hortifrúti

Solução ponta a ponta (ETL, Modelagem Dimensional Star Schema, Machine Learning e Dashboards Interativos) desenvolvida em Python (Google Colab + Plotly) para previsão de demanda sensível ao clima e simulação de reabastecimento de perecíveis.

## Estrutura do Repositório
- `pipeline_bi_analytics_hortifruti.ipynb`: Notebook completo com geração/ingestão de dados, limpeza, modelagem dimensional, treinamento de modelos (Random Forest) e geração dos dashboards.
- `dim_tempo.csv`, `dim_produto.csv`, `fato_operacao_diaria.csv`: Tabelas do modelo dimensional (Star Schema).
- `resultados_predicao_e_simulacao.csv`: Predições no horizonte de teste (90 dias) e simulação da política de compras.
- `dashboard_1_executivo.png` / `.html`: Visão Executiva e Financeira.
- `dashboard_2_operacao_clima.png` / `.html`: Operação Hortifrúti e Sensibilidade Climática.
- `dashboard_3_analytics_simulacao.png` / `.html`: Acurácia Preditiva e Simulação de Compras.

## Dicionário de Dados Principais (`fato_operacao_diaria.csv` e `resultados_predicao_e_simulacao.csv`)
| Coluna | Tipo | Descrição |
| :--- | :--- | :--- |
| `data` | Date | Data da movimentação diária (`YYYY-MM-DD`). |
| `sku` | String | Identificador único do produto hortifrúti (`HF01` a `HF05`). |
| `demanda_real_un` | Integer | Demanda total observada no dia (unidades). |
| `vendas_un` | Integer | Volume efetivamente vendido (unidades). |
| `quebra_un` | Integer | Volume perdido por perecibilidade/deterioração (unidades). |
| `ruptura_un` | Integer | Demanda não atendida por falta de estoque (unidades). |
| `temp_media_c` | Float | Temperatura média diária (°C). |
| `precipitacao_mm` | Float | Precipitação pluviométrica acumulada no dia (mm). |
| `prev_demanda_clima` | Integer | Demanda prevista pelo modelo Random Forest com variáveis climáticas. |
| `compra_otimizada_un` | Integer | Sugestão de compra calculada a partir da previsão ajustada. |

## Dashboards Gerados
![Dashboard 1](dashboard_1_executivo.png)
![Dashboard 2](dashboard_2_operacao_clima.png)
![Dashboard 3](dashboard_3_analytics_simulacao.png)

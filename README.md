# Análise Espaço-Temporal de Focos de Calor em Manaus (2026)

Análise exploratória e pipeline SQL/Python sobre registros de focos de calor do programa **BDQueimadas (INPE)** para o município de Manaus-AM entre janeiro e dezembro de 2026 ($N = 1.174$ registros).

## Objetivos Técnicos
- Tratamento de encoding (`UTF-8-SIG` / remoção de BOM) e limpeza de valores sentinela negativos (`-999`) em variáveis meteorológicas.
- Modelagem relacional em memória (**SQLite**) utilizando *Common Table Expressions* (CTEs) e *Window Functions* para cálculo de participação mensal.
- Avaliação da relação entre estiagem (`DiaSemChuva`), frequência de focos e potência radiativa do fogo (`FRP`).

## Principais Achados
1. **Alta Sazonalidade:** O trimestre agosto–outubro concentrou **87,73%** dos focos do ano, com pico absoluto em **setembro (458 focos / 39,01%)**.
2. **Gatilho de Estiagem:** Em agosto, a média de dias consecutivos sem chuva saltou de **2,4 para 9,4 dias**, precedendo o pico de ocorrências em setembro.
3. **Volume vs. Intensidade:** Embora setembro tenha liderado em número de registros, **novembro apresentou a maior intensidade média (`21,94 MW` de FRP)**, indicando queimas mais energéticas no encerramento do período seco.

![Focos de Calor e Intensidade FRP em Manaus 2026](focos_manaus_2026.png)

## Metodologia e Cálculos

### 1. Pré-processamento e Higienização (`pandas`)
- **Padronização Temporal:** Conversão de `DataHora` para formato datetime e extração da granularidade mensal (`AAAA-MM`) para agregação:
  ```python
  df["DataHora"] = pd.to_datetime(df["DataHora"], errors="coerce")
  df["mes"] = df["DataHora"].dt.to_period("M").astype(str)
  ```
- **Tratamento de Valores Sentinela:** Substituição das flags negativas (`-999`) usadas pelo INPE para ausência de medição por valores nulos (`None`/`NULL`), garantindo que a função `AVG()` do SQL considere apenas leituras válidas:
  ```python
  for col in ["DiaSemChuva", "RiscoFogo", "FRP"]:
      df.loc[df[col] < 0, col] = None
  ```

### 2. Modelagem Analítica (`SQLite`)
A consulta principal utiliza uma **CTE (`base_mensal`)** para consolidar as métricas por mês e uma **Window Function (`OVER ()`)** para calcular a representatividade percentual de cada mês sobre o total anual sem perder a granularidade mensal:

```sql
WITH base_mensal AS (
    SELECT 
        mes,
        COUNT(*) AS total_focos,
        ROUND(AVG(FRP), 2) AS frp_medio,
        ROUND(AVG(DiaSemChuva), 1) AS media_dias_sem_chuva
    FROM focos
    GROUP BY mes
)
SELECT 
    mes,
    total_focos,
    ROUND(100.0 * total_focos / SUM(total_focos) OVER (), 2) AS pct_do_ano,
    frp_medio,
    media_dias_sem_chuva
FROM base_mensal
ORDER BY mes;
```
- **`COUNT(*)` (`total_focos`):** Contabiliza o volume mensal de detecções de satélite.
- **`AVG(FRP)` (`frp_medio`):** Calcula a potência radiativa média do fogo (MW) por mês.
- **`AVG(DiaSemChuva)` (`media_dias_sem_chuva`):** Mede a estiagem média acumulada antes das ocorrências no mês.
- **`SUM(total_focos) OVER ()` (`pct_do_ano`):** Calcula a proporção mensal ($\frac{100.0 \times \text{focos}_{\text{mês}}}{\text{focos}_{\text{ano}}}$), evidenciando o peso de setembro ($39,01\%$) e do trimestre agosto–outubro ($87,73\%$).

### 3. Visualização de Eixo Duplo (`matplotlib`)
Para comparar grandezas com escalas distintas no mesmo gráfico, utilizou-se `ax1.twinx()`, cruzando o volume absoluto de focos (barras no eixo esquerdo) com a intensidade média em Megawatts (linha no eixo direito).

## Estrutura do Repositório
- `01_analise_focos_manaus_2026.ipynb`: Notebook completo com ETL em Python, consultas analíticas em SQLite e geração da visualização.
- `focos_manaus_2026.png`: Gráfico comparativo entre volume mensal de focos e FRP médio.

## Tecnologias Utilizadas
- **Python 3** (`pandas`, `matplotlib`)
- **SQL** (`SQLite` — CTEs e Window Functions)
- **Fonte de Dados:** INPE / BDQueimadas (2026)

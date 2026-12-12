# manaus-wildfire-analysis-2026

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

## Estrutura do Repositório
- `01_analise_focos_manaus_2026.ipynb`: Notebook completo com ETL em Python, consultas analíticas em SQLite e geração da visualização.
- `focos_manaus_2026.png`: Gráfico de barras e linhas comparando volume mensal de focos e FRP médio.

## Tecnologias Utilizadas
- **Python 3** (`pandas`, `matplotlib`)
- **SQL** (`SQLite` — CTEs e Window Functions)
- **Fonte de Dados:** INPE / BDQueimadas (2026)

# House Prices

Projeto de análise de preços de imóveis na Califórnia usando Python e aprendizado de máquina. O notebook explora os dados, prepara as variáveis e demonstra tarefas de regressão, classificação e agrupamento.

## Dados

O conjunto de dados é carregado diretamente deste arquivo CSV:

<https://raw.githubusercontent.com/ageron/handson-ml/master/datasets/housing/housing.csv>

É necessário ter conexão com a internet para carregar os dados ao executar o notebook.

## Análises realizadas

- **Regressão linear:** estima o valor mediano dos imóveis (`median_house_value`).
- **Classificação:** prevê se o valor do imóvel está acima da mediana do conjunto de dados.
- **Agrupamento com K-Means:** agrupa regiões com base nas coordenadas geográficas (`longitude` e `latitude`).

O notebook também apresenta métricas para avaliar os modelos:

- **Regressão:** MAE, MSE, RMSE, MAPE e R².
- **Classificação:** matriz de confusão, acurácia, precisão, revocação e F1-score.
- **Agrupamento:** WSS, Calinski-Harabasz, Silhouette, Davies-Bouldin e Dunn.

As fórmulas das métricas são exibidas no notebook em células Markdown com LaTeX.

## Como executar

1. Instale Python e Jupyter Notebook, ou use o suporte a notebooks do Visual Studio Code.
2. Instale as bibliotecas utilizadas:

   ```bash
   python -m pip install numpy pandas matplotlib seaborn scikit-learn scipy
   ```

3. Abra `Houses.ipynb` e execute as células em ordem.

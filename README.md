Telecom X – Previsão de Churn de Clientes
📌 Sobre o Projeto

Este projeto tem como objetivo prever a evasão de clientes (Churn) da empresa fictícia Telecom X utilizando técnicas de Machine Learning.

A análise foi realizada em um notebook do Google Colab, onde foram aplicadas etapas completas de um pipeline de ciência de dados:

preparação dos dados

análise exploratória

engenharia de atributos

treinamento de modelos preditivos

avaliação de desempenho

interpretação das variáveis mais importantes

O objetivo final é identificar clientes com maior probabilidade de cancelar seus serviços, permitindo que a empresa desenvolva estratégias de retenção.

🎯 Objetivos do Projeto

Preparar os dados para modelagem de Machine Learning

Identificar fatores relacionados à evasão de clientes

Treinar modelos de classificação para prever churn

Avaliar o desempenho dos modelos com métricas adequadas

Identificar as variáveis mais importantes para a previsão

 Tecnologias Utilizadas

Este projeto utiliza ferramentas amplamente usadas em Data Science:

Python

Pandas

NumPy

Seaborn

Matplotlib

Scikit-learn

Google Colab

📂 Estrutura do Projeto
telecom-churn-prediction
│
├── Telecom_Churn_Analysis.ipynb
├── telecom_churn_tratado.csv
├── README.md
⚙️ Etapas do Projeto
1️⃣ Extração dos Dados

Os dados foram carregados a partir de um arquivo CSV contendo informações sobre clientes da telecomunicação.

Principais variáveis incluem:

tempo de contrato

valor total gasto

tipo de serviço contratado

método de pagamento

churn (cancelamento)

2️⃣ Limpeza e Preparação dos Dados

Nesta etapa foram realizados:

tratamento de valores nulos

conversão de tipos de dados

remoção de colunas irrelevantes (como customerID)

3️⃣ Encoding de Variáveis Categóricas

As variáveis categóricas foram transformadas em variáveis numéricas utilizando One Hot Encoding com:

pd.get_dummies()

Isso permite que os algoritmos de Machine Learning interpretem corretamente as informações.

📊 Análise Exploratória de Dados

Durante a análise foram criados diversos gráficos para entender os padrões de evasão.

Distribuição de Churn

Gráfico que mostra a proporção de clientes que cancelaram ou não o serviço.

sns.countplot(x="Churn")
Matriz de Correlação

Permite visualizar quais variáveis possuem maior relação entre si e com a evasão.

sns.heatmap(df.corr())
 Modelos de Machine Learning

Foram treinados dois modelos de classificação.

📌 Modelo 1 — Regressão Logística

Modelo estatístico amplamente utilizado para problemas de classificação binária.

Vantagens:

simples e interpretável

bom desempenho em muitos problemas de classificação

🌳 Modelo 2 — Random Forest

Algoritmo baseado em árvores de decisão, que combina múltiplas árvores para melhorar a precisão.

Vantagens:

maior capacidade de capturar padrões complexos

robusto contra overfitting

fornece importância das variáveis

📈 Avaliação dos Modelos

Os modelos foram avaliados utilizando métricas como:

Acurácia

Precision

Recall

F1-score

Também foi utilizada uma matriz de confusão para visualizar os acertos e erros do modelo.

🔎 Importância das Variáveis

O modelo Random Forest permitiu identificar quais fatores têm maior impacto na evasão de clientes.

Entre os principais fatores geralmente encontrados estão:

tempo de contrato

valor total gasto

tipo de plano contratado

método de pagamento

Essas informações são extremamente úteis para decisões estratégicas da empresa.

📊 Principais Gráficos do Projeto

O notebook inclui visualizações importantes para análise:

Distribuição de churn

Matriz de correlação

Matriz de confusão

Importância das variáveis

Análise exploratória de comportamento dos clientes

📌 Conclusão

A análise mostrou que é possível utilizar Machine Learning para prever a evasão de clientes com boa precisão.

O modelo Random Forest apresentou melhor desempenho em comparação com a regressão logística, sendo capaz de capturar relações mais complexas entre as variáveis.

Esses resultados permitem que a empresa identifique clientes com alto risco de cancelamento e implemente estratégias de retenção, como:

ofertas personalizadas

melhoria de planos

atendimento direcionado

Assim, a utilização de modelos preditivos pode gerar vantagem competitiva e aumento da retenção de clientes.

👩‍💻 Autora

Dalila Vieira

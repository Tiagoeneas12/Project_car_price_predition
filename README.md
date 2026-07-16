# 🚗 Car Price Prediction — Regressão

Este repositório contém um projeto de **Machine Learning (Regressão)** aplicado a um dataset de veículos usados.

O objetivo é prever o preço de venda (**Price**) de um veículo com base em características como fabricante, modelo, ano de fabricação, quilometragem, motorização, tipo de combustível, transmissão, tração, categoria e demais atributos.

Este projeto foi desenvolvido com foco educacional, visando praticar **análise exploratória de dados, pipelines de pré-processamento, modelagem de regressão, validação cruzada, comparação de modelos e avaliação de desempenho**.

---

## 🎯 Objetivo do projeto

* Explorar e analisar o dataset de veículos usados (EDA)
* Identificar os principais fatores que influenciam o preço dos veículos
* Realizar pré-processamento de variáveis categóricas e numéricas
* Construir pipelines de Machine Learning com `scikit-learn`
* Treinar e comparar diferentes modelos de regressão
* Avaliar o desempenho dos modelos utilizando validação cruzada
* Selecionar o modelo com melhor capacidade de generalização
* Exportar o modelo final para utilização em futuras aplicações

---

## 📁 Organização do projeto

```
├── dados/                 <- Dataset utilizado no projeto
│
├── notebooks/             <- Notebooks de exploração e modelagem
│   ├── 01-eda.ipynb       <- Análise exploratória dos dados
│   ├── 02-model.ipynb     <- Pré-processamento, modelagem e avaliação
│   │
│   └── src/               <- Código auxiliar do projeto
│       ├── __init__.py
│       ├── config.py      <- Configurações gerais do projeto
│       ├── graficos.py    <- Funções para visualização dos dados e comparação de modelos
│       ├── models.py      <- Funções de treinamento e validação dos modelos
│       └── auxiliares.py  <- Funções auxiliares do projeto
│
├── modelos/               <- Modelos treinados e serializados (.joblib)
├── relatorios/            <- Relatórios e visualizações geradas
│   └── imagens/
│
├── .gitignore
├── LICENSE
├── environment.yml
├── README.md
```

---

## 📚 Dataset

O conjunto de dados contém informações de veículos usados anunciados para venda, incluindo características técnicas e comerciais.

As principais variáveis presentes na base são:

| Coluna | Descrição |
|---------|-----------|
| `Manufacturer` | Fabricante do veículo |
| `Model` | Modelo do veículo |
| `Prod_year` | Ano de fabricação |
| `Category` | Categoria do veículo |
| `Leather_interior` | Possui interior em couro |
| `Fuel_type` | Tipo de combustível |
| `Engine_volume` | Volume do motor |
| `Mileage` | Quilometragem do veículo |
| `Cylinders` | Número de cilindros |
| `Gear_box_type` | Tipo de transmissão |
| `Drive_wheels` | Tipo de tração |
| `Doors` | Número de portas |
| `Wheel` | Lado da direção |
| `Color` | Cor do veículo |
| `Airbags` | Quantidade de airbags |
| `Levy` | Taxa aplicada ao veículo |
| `Price` | Preço do veículo (**variável-alvo**) |

---

## ⚙️ Configuração do ambiente

Clone o repositório:

```bash
git clone https://github.com/<seu-usuario>/<nome-do-repositorio>
cd <nome-do-repositorio>
```

Crie o ambiente:

```bash
conda env create -f environment.yml
conda activate machine_learning
```

Execute os notebooks na pasta:

```
notebooks/
```

---

## 🧠 Estrutura do pipeline

O projeto segue uma arquitetura modular para facilitar manutenção, reutilização e escalabilidade.

* **config.py** → centraliza caminhos, parâmetros e configurações gerais do projeto.
* **graficos.py** → funções responsáveis pelas visualizações da análise exploratória e comparação dos modelos.
* **models.py** → funções de treinamento, validação cruzada e avaliação dos algoritmos de regressão.
* **auxiliares.py** → funções auxiliares utilizadas durante o desenvolvimento do projeto.

Essa estrutura torna o código mais organizado e facilita futuras expansões do projeto.

---

## 📊 Etapas do projeto

1. Análise exploratória dos dados (EDA)
2. Tratamento de valores ausentes
3. Remoção de inconsistências e registros inválidos
4. Engenharia e transformação de variáveis
5. Pré-processamento utilizando `ColumnTransformer`
6. Construção de Pipelines de Machine Learning
7. Validação cruzada utilizando `KFold`
8. Comparação entre diferentes algoritmos de regressão
9. Avaliação do modelo final
10. Exportação do modelo treinado

---

## 📈 Modelos utilizados

* Dummy Regressor (baseline)
* Linear Regression
* Ridge Regression
* Lasso Regression
* ElasticNet
* Decision Tree Regressor
* Random Forest Regressor
* Gradient Boosting Regressor
* XGBoost Regressor
* LightGBM Regressor

> A comparação entre diferentes algoritmos permite identificar qual modelo apresenta melhor capacidade de generalização para o problema de previsão de preços de veículos.

---

## 📏 Métricas de avaliação

* MAE (Mean Absolute Error)
* RMSE (Root Mean Squared Error)
* R² Score
* Tempo de treinamento (s)

---

## 🔎 Principais insights

* O **ano de fabricação** apresenta forte influência sobre o preço dos veículos, com modelos mais recentes tendendo a possuir maior valor de mercado.
* A **quilometragem** possui relação inversa com o preço, indicando depreciação conforme o veículo acumula uso.
* Características como **fabricante**, **modelo**, **tipo de combustível** e **volume do motor** exercem impacto significativo na precificação.
* A base apresenta variáveis categóricas com alta cardinalidade, exigindo técnicas adequadas de codificação para utilização em modelos de Machine Learning.
* A comparação entre diferentes algoritmos mostrou que modelos baseados em árvores apresentaram melhor desempenho na captura das relações não lineares presentes nos dados.

---

## 🧠 Objetivo educacional

Este projeto foi desenvolvido para praticar:

* Machine Learning supervisionado (Regressão)
* Análise Exploratória de Dados (EDA)
* Engenharia de Features
* Pré-processamento utilizando `ColumnTransformer`
* Construção de Pipelines com `scikit-learn`
* Validação Cruzada (`KFold`)
* Comparação de algoritmos de regressão
* Avaliação de modelos de Machine Learning
* Organização modular de projetos em Python

---

## 📄 Licença

Projeto desenvolvido para fins educacionais e de composição de portfólio em Ciência de Dados.

Sinta-se à vontade para utilizar como referência em estudos e projetos pessoais. Consulte o arquivo [LICENSE](LICENSE) para mais informações.
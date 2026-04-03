# 🛒 Market Basket Analysis: Inteligência de Varejo com BigQuery & Python

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Google Cloud](https://img.shields.io/badge/GoogleCloud-%234285F4.svg?style=for-the-badge&logo=google-cloud&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)

Este projeto implementa um pipeline de **Análise de Cesta de Compras (Market Basket Analysis)** para identificar padrões de consumo e regras de associação entre produtos. Ele utiliza o **Google BigQuery** como fonte de dados e a biblioteca **MLxtend** para o processamento do algoritmo **Apriori**.

---

## 🔗 Contexto e Origem dos Dados

Os dados utilizados nesta análise (tabelas de fatos e dimensões) são provenientes de um ecossistema de dados completo. Para entender como os dados foram modelados, limpos e carregados no BigQuery, acesse o projeto de infraestrutura:

👉 **[Pipeline de Dados Varejo: BigQuery & Python](https://github.com/andrelcolombo/Pipeline_de_Dados_Varejo_BigQuery_Python)**

---

## 🚀 Estrutura da Análise

O notebook `Analise_MBA.ipynb` percorre as seguintes etapas técnicas:

1.  **Extração**: Conexão segura com o BigQuery via conta de serviço para coletar transações.
2.  **Engenharia de Atributos**: Pivotagem e codificação binária (One-Hot Encoding) para transformar o histórico de vendas em uma matriz de presença/ausência de itens.
3.  **Data Mining**: Execução do algoritmo **Apriori** com suporte mínimo de 0.3 para filtrar conjuntos de itens frequentes.
4.  **Geração de Regras**: Cálculo de métricas de Confiança, Lift e Alavancagem para validar a força das associações.

## 🛠️ Tecnologias e Bibliotecas

* **Google Cloud BigQuery**: Armazenamento e processamento escalável de dados.
* **Python 3.13**: Versão utilizada para o desenvolvimento.
* **MLxtend**: Biblioteca especializada para regras de associação.
* **Pandas**: Manipulação de DataFrames e pivotagem.
* **Watermark**: Utilizado para garantir a reprodutibilidade, registrando as versões dos pacotes.

## 📊 Insights de Negócio

As regras extraídas permitem ações práticas como:
* **Cross-selling**: Sugestão de produtos complementares no checkout.
* **Layout de Loja/E-commerce**: Posicionamento estratégico de produtos que costumam ser comprados juntos (ex: Produto F e Produto J).
* **Promoções Combinadas**: Criação de pacotes (bundles) baseados em regras com alto *Lift* e *Confiança*.

---

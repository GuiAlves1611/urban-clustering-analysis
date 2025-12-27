# 🌍 City Lifestyle Clustering Analysis

## 📌 Visão Geral
Este projeto aplica **Aprendizado Não Supervisionado (K-Means)** para identificar **padrões de estilo de vida entre cidades ao redor do mundo**, com base em indicadores socioeconômicos, ambientais, tecnológicos e de bem-estar.

O objetivo é **segmentar cidades em grupos homogêneos**, permitindo análises comparativas e apoio à tomada de decisão em contextos como:
- planejamento urbano  
- políticas públicas  
- qualidade de vida  
- estudos socioeconômicos  

---

## 🎯 Objetivos do Projeto
- Analisar dados urbanos multidimensionais
- Aplicar técnicas de **normalização e clustering**
- Determinar o número ideal de clusters
- Avaliar a qualidade do agrupamento com **Silhouette Score**
- Interpretar e nomear os clusters de forma clara e acionável

---

## 📊 Dataset
O dataset contém informações agregadas por cidade, incluindo:

### 🔢 Variáveis Numéricas
- `population_density` — densidade populacional  
- `avg_income` — renda média  
- `avg_rent` — aluguel médio  
- `internet_penetration` — penetração de internet (%)  
- `air_quality_index` — índice de qualidade do ar  
- `public_transport_score` — qualidade do transporte público  
- `green_space_ratio` — proporção de áreas verdes  
- `happiness_score` — índice de felicidade  

### 🌎 Variáveis Categóricas
- Continente (codificado via One-Hot Encoding):
  - África
  - Ásia
  - Europa
  - América do Norte
  - América do Sul
  - Oceania

---

## 🧠 Metodologia

### 🔹 Pré-processamento
- One-Hot Encoding para variáveis categóricas
- Testes com diferentes técnicas de escala
- **Normalizer** escolhido por apresentar melhor separação entre clusters

> ℹ️ Observação: o Normalizer foi utilizado apenas para o treinamento do modelo.  
> As análises finais e interpretações são feitas sobre os valores **originais**.

---

### 🔹 Escolha do Número de Clusters
Foram testados diferentes valores de `k`, avaliados por:
- **Método do Cotovelo**
- **Silhouette Score**

📌 O melhor desempenho foi obtido com:
- **k = 2**
- **Silhouette Score ≈ 0.68**

---

### 🔹 Modelo Utilizado
- **K-Means Clustering**
- Inicialização: `k-means++`
- Artefatos salvos para reutilização:
  - `kmeans_model.pkl`
  - `scaler.pkl`

---

## 📈 Resultados e Interpretação dos Clusters

### 🟢 Cluster 0 — Cidades em Desenvolvimento
Características predominantes:
- Alta densidade populacional
- Menor renda média
- Aluguel mais acessível
- Menor índice de felicidade
- Infraestrutura digital e urbana mais limitada

➡️ Majoritariamente associado a cidades de:
- África
- Parte da Ásia
- América do Sul

---

### 🔵 Cluster 1 — Cidades Desenvolvidas
Características predominantes:
- Renda média elevada
- Alto custo de aluguel
- Excelente penetração de internet
- Melhor qualidade ambiental
- Maior índice de felicidade
- Transporte público mais eficiente

➡️ Majoritariamente associado a cidades de:
- Europa
- América do Norte
- Oceania


### Distribuição Continental dos Clusters
O gráfico abaixo mostra a concentração de cidades por continente em cada cluster, evidenciando que o agrupamento capturou padrões geográficos e socioeconômicos relevantes.

![Distribuição Continental por Cluster](images/cluster_continents.png)

---

## 🚀 Como Executar o Projeto
- git clone https://github.com/GuiAlves1611/estilo-de-vida-cidades.git
- cd estilo-de-vida-cidades

### Criar e ativar ambiente virtual
- python -m venv venv
- venv\Scripts\activate   # Windows

### Instalar dependências
- pip install -r requirements.txt
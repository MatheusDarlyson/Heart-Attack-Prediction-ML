# 🩺 Análise Preditiva de Risco de Ataque Cardíaco com Classificação

Este repositório contém o projeto de análise preditiva para identificar a propensão de pacientes sofrerem um ataque cardíaco, utilizando dados de saúde e aplicando diferentes modelos de classificação de Machine Learning.

O principal objetivo é avaliar e comparar o desempenho (Acurácia e Precisão) dos modelos para determinar qual é o mais adequado para ser implementado em um sistema de diagnóstico, auxiliando profissionais de saúde na detecção precoce.

## 💾 Conjunto de Dados

Os dados utilizados são provenientes de um arquivo `saude.csv` e contêm diversas características de pacientes relevantes para a saúde cardiovascular.

### **Variáveis Explicativas (X)**

As características consideradas altamente relacionadas ao problema, conforme determinado por um especialista de saúde, são:

1.  `idade` (Idade do paciente)
2.  `tipoDorPeito` (Tipo de dor no peito)
3.  `pressaoRepouso` (Pressão arterial em repouso)
4.  `colesterol` (Taxa de colesterol)
5.  `acucarSangue` (Resultado do exame de açúcar no sangue)
6.  `eletrocardiograma` (Resultado do exame eletrocardiograma)
7.  `freqCardiacaMax` (Frequência cardíaca máxima observada)

### **Variável Resposta (Y)**

A variável alvo para classificação é:

* `ataqueCardiaco` (Indicador de ataque cardíaco: 1 para alta chance, 0 para pouca chance)

## 💻 Modelos de Classificação Avaliados

Foram treinados e avaliados 3 classificadores da biblioteca `scikit-learn`:

1.  **SVM** (`SVC()`)
2.  **Random Forest** (`RandomForestClassifier`) com **1000 árvores**
3.  **KNN** (`KNeighborsClassifier`) com **5 vizinhos**

### **Metodologia de Avaliação**

A base de dados foi dividida em conjuntos de **Treino (70%)** e **Teste (30%)**. Para garantir a robustez da análise, o desempenho de cada modelo foi analisado a partir de **50 execuções** (iterações), utilizando as métricas:

* **Acurácia (Accuracy):** Medida de quão corretas são as classificações no geral.
* **Precisão (Precision):** Medida da proporção de identificações positivas que foram realmente corretas (importante para evitar falsos positivos no diagnóstico).

### **Resultados Médios**

| Modelo | Acurácia Média | Precisão Média |
| :----- | :------------: | :------------: |
| SVM    | 0.65           | 0.65           |
| **Random Forest** | **0.71** | **0.73** |
| KNN    | 0.63           | 0.65           |

O modelo **Random Forest** demonstrou o **melhor desempenho médio** em ambas as métricas (Acurácia de **0.71** e Precisão de **0.73**) ao longo das 50 iterações.

## 🚀 Predição com o Melhor Modelo

O modelo **Random Forest** (Modelo 2) foi escolhido para a predição final de um novo paciente, devido ao seu desempenho superior.

**Características do Novo Paciente:**
* Idade: 51
* Tipo de Dor no Peito: 2
* Pressão do Paciente: 110
* Colesterol: 175
* Açúcar no Sangue: 1
* Resultado do Eletrocardiograma: 1
* Frequência Cardíaca Máxima: 123

**Resultado da Predição:**

A saída do código indica: `Muita chance de sofrer ataque cardíaco`.

---
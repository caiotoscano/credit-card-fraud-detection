# Detecção de Fraude em Cartões de Crédito com Machine Learning

## Descrição do Projeto

Este projeto tem como objetivo analisar e construir modelos de **Machine Learning para detecção de fraudes em transações de cartão de crédito**. A base de dados utilizada apresenta um **alto desbalanceamento entre as classes**, situação comum em problemas reais de fraude, onde as transações fraudulentas representam uma pequena fração do total.

Durante o desenvolvimento, foram exploradas diferentes abordagens para lidar com o desbalanceamento e melhorar a capacidade do modelo em identificar fraudes.

O classificador que apresentou melhor desempenho nos experimentos foi o **XGBoost**, sendo selecionado como modelo final para análise comparativa.
Isso impossibilita:

- Interpretar o significado real das variáveis
- Realizar engenharia de atributos baseada em conhecimento de domínio
- Produzir análises de negócio mais aprofundadas

---

### 2. Modelo não exportado

O modelo final **não foi exportado** ou salvo como artefato do projeto.

---

### 3. Interface de Previsão não implementada

Não foi desenvolvido um **dashboard ou aplicação com Streamlit** para realizar previsões em novas transações.

Isso ocorreu principalmente porque, devido à anonimização completa das variáveis, **não seria possível interpretar ou validar corretamente novas entradas de dados em um cenário real**.

---

## Tecnologias Utilizadas

- Python
- Pandas
- NumPy
- Scikit-Learn
- XGBoost
- Imbalanced-Learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Possíveis Melhorias

Caso uma base com variáveis interpretáveis estivesse disponível, seria possível evoluir o projeto com:

- Engenharia de atributos baseada em comportamento de compra
- Explicabilidade de modelos (SHAP ou LIME)
- Deploy do modelo
- API de previsão
- Dashboard interativo com Streamlit
- Monitoramento de performance do modelo

---

## Conclusão

Este projeto demonstrou os desafios envolvidos na **detecção de fraudes em cenários altamente desbalanceados** e explorou diferentes abordagens para lidar com esse problema.

Mesmo com limitações na interpretabilidade das variáveis, foi possível testar técnicas relevantes de **tratamento de dados, balanceamento e modelagem**, com destaque para o desempenho do **XGBoost** como classificador principal.

O trabalho reforça a importância de estratégias específicas para problemas de fraude, onde identificar corretamente a classe minoritária é fundamental.

---

## Objetivos

- Explorar e compreender uma base de dados de detecção de fraude em cartão de crédito.
- Lidar com o problema de **desbalanceamento severo entre as classes**.
- Testar diferentes estratégias de pré-processamento e balanceamento.
- Comparar o desempenho de diferentes classificadores.
- Avaliar o impacto das técnicas de tratamento de dados no desempenho dos modelos.

---

## Base de Dados

A base utilizada contém transações de cartão de crédito previamente anonimizada.

Características importantes:

- As variáveis foram **anonimizadas**, sendo representadas como:
  V1, V2, V3...

- Essa anonimização impede a interpretação direta do significado das variáveis.
- A classe alvo indica se a transação é **fraudulenta ou legítima**.
- Existe **desbalanceamento severo**, com uma quantidade muito maior de transações legítimas em comparação com fraudulentas.

Essa característica torna o problema mais desafiador e exige técnicas específicas para modelagem.

---

## Estrutura do Projeto

    ProjetoDeteccaoFraude/
    │
    ├── notebooks/
    │ ├── 01_eda.ipynb
    │ └── 02_modelos_parte_01.ipynb
    │ └── 02_modelos_parte_02.ipynb
    │
    ├── dados/
    │ └── creditcard.csv
    │ └── creditcard.parquet
    │  
    ├──modelos
    │  
    ├──referencias
    │ └──01_dicionario_de_dados.md
    │  
    ├──relatorios
    │  
    ├──ambiente.yml
    │     
    └── README.md


Descrição:

- **analise_outliers.ipynb**  
  Notebook responsável pela análise exploratória e tratamento de dados utilizando uma abordagem baseada na **correção de outliers apenas na classe predominante**.

- **imbalance_learning.ipynb**  
  Notebook focado em técnicas de balanceamento utilizando a biblioteca **Imbalanced-Learn**, explorando métodos para lidar com o desbalanceamento da base.

---

## Abordagens Utilizadas

### 1. Tratamento de Outliers na Classe Predominante

Uma das estratégias testadas consistiu em **corrigir apenas os outliers presentes na classe majoritária**, evitando alterar artificialmente a distribuição da classe minoritária (fraudes).

Essa abordagem buscou:

- Reduzir ruído nos dados
- Preservar a distribuição real das fraudes
- Melhorar a separação entre as classes

---

### 2. Técnicas de Balanceamento com Imbalanced-Learn

Em outro notebook foram utilizadas técnicas da biblioteca **Imbalanced-Learn** para lidar com o desbalanceamento da base.

Entre os experimentos realizados estão:

- Estratégias de reamostragem
- Balanceamento entre classes
- Avaliação do impacto dessas técnicas no desempenho dos modelos

---

## Modelagem

Diversos classificadores foram testados ao longo do projeto.

O modelo que apresentou melhor desempenho foi:

### XGBoost (Extreme Gradient Boosting)

Motivos da escolha:

- Alta capacidade de generalização
- Robustez em problemas com dados tabulares
- Melhor desempenho nas métricas avaliadas durante os testes

---

## Métricas de Avaliação

Devido ao desbalanceamento da base, métricas tradicionais como **acurácia isolada não são suficientes** para avaliar corretamente o desempenho do modelo.

Foram consideradas métricas mais adequadas para esse tipo de problema, como:

- Precision
- Recall
- F1-score
- Matriz de confusão

Essas métricas permitem avaliar melhor a capacidade do modelo em **identificar corretamente transações fraudulentas**.

---

## Limitações do Projeto

Algumas limitações foram identificadas durante o desenvolvimento:

### 1. Anonimização das Variáveis


Isso impossibilita:

- Interpretar o significado real das variáveis
- Realizar engenharia de atributos baseada em conhecimento de domínio
- Produzir análises de negócio mais aprofundadas

---

### 2. Modelo não exportado

O modelo final **não foi exportado** ou salvo como artefato do projeto.

---

### 3. Interface de Previsão não implementada

Não foi desenvolvido um **dashboard ou aplicação com Streamlit** para realizar previsões em novas transações.

Isso ocorreu principalmente porque, devido à anonimização completa das variáveis, **não seria possível interpretar ou validar corretamente novas entradas de dados em um cenário real**.

---

## Tecnologias Utilizadas

- Python
- Pandas
- NumPy
- Scikit-Learn
- XGBoost
- Imbalanced-Learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Possíveis Melhorias

Caso uma base com variáveis interpretáveis estivesse disponível, seria possível evoluir o projeto com:

- Engenharia de atributos baseada em comportamento de compra
- Explicabilidade de modelos (SHAP ou LIME)
- Deploy do modelo
- API de previsão
- Dashboard interativo com Streamlit
- Monitoramento de performance do modelo

---

## Conclusão

Este projeto demonstrou os desafios envolvidos na **detecção de fraudes em cenários altamente desbalanceados** e explorou diferentes abordagens para lidar com esse problema.

Mesmo com limitações na interpretabilidade das variáveis, foi possível testar técnicas relevantes de **tratamento de dados, balanceamento e modelagem**, com destaque para o desempenho do **XGBoost** como classificador principal.

O trabalho reforça a importância de estratégias específicas para problemas de fraude, onde identificar corretamente a classe minoritária é fundamental.

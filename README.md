# Trabalho 02 - Classificação de Batimentos Cardíacos (ECG)

**Faculdade UCL** **Disciplina:** Inteligência Artificial  
**Professora:** Leticia Araújo Silva  

---

## 📋 Descrição do Projeto

Este projeto consiste no desenvolvimento de um sistema de Inteligência Artificial para a classificação de batimentos cardíacos utilizando o dataset **MIT-BIH Arrhythmia**.
O objetivo é auxiliar no diagnóstico de arritmias cardíacas através da análise morfológica do sinal de ECG.

O trabalho aborda duas estratégias principais conforme solicitado na especificação:
1.  **Análise Não-Supervisionada (K-Means):** Para explorar a separabilidade natural dos dados.
2.  **Classificação Supervisionada (Rede Neural):** Para mapear os sinais de ECG em suas respectivas classes diagnósticas.

## 📂 Estrutura do Repositório

* `TRABALHO02IA.ipynb`: Código-fonte completo (Python/Google Colab) com a implementação do K-Means e da Rede Neural.
* `relatorio.pdf`: Relatório detalhado com a metodologia, análise dos clusters e métricas de desempenho.
* `README.md`: Este arquivo, contendo as instruções de execução e descrição do projeto.

## 💾 Sobre o Dataset

Foi utilizada a versão pré-processada do **MIT-BIH Arrhythmia Database** disponível no Kaggle. O dataset contém batimentos segmentados, onde cada amostra possui 187 features.

[cite_start]As classes alvo são:
* **0 (N):** Normal
* **1 (S):** Arritmia Supraventricular
* **2 (V):** Arritmia Ventricular
* **3 (F):** Batimento de Fusão
* **4 (Q):** Batimento Desconhecido

## 🚀 Como Executar

O código foi desenvolvido para ser executado na plataforma **Google Colab**.

### Pré-requisitos
* Conta no Google.
* Arquivos do dataset (`mitbih_train.csv` e `mitbih_test.csv`).

### Passo a Passo
1.  Baixe o dataset no Kaggle: [Link para o Kaggle](https://www.kaggle.com/shayanfazeli/heartbeat)
2.  Abra o arquivo `notebook_ecg.ipynb` no Google Colab.
3.  Faça o upload dos arquivos `.csv` para a sessão do Colab (menu lateral esquerdo > ícone de pasta).
4.  Execute todas as células sequencialmente.


## 🛠️ Tecnologias Utilizadas

* **Linguagem:** Python
* **Bibliotecas:**
    * Pandas & NumPy (Manipulação de dados)
    * Matplotlib & Seaborn (Visualização)
    * Scikit-Learn (K-Means e Métricas)
    * TensorFlow/Keras (Rede Neural Artificial - CNN 1D)

## 👥 Autor

Este trabalho foi desenvolvido por:

* **Vitor Borges Salazar**

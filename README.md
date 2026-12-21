![Hardcode](https://img.shields.io/badge/Hardcode-red?style=for-the-badge)
# Machine Learning em Python — Previsão de Score de Crédito

![Python](https://img.shields.io/badge/Python-3-14354C?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Prep-150458?style=for-the-badge&logo=pandas&logoColor=white)

Projeto de classificação supervisionada em **Python** e **Scikit-learn** para prever o `score_credito` de clientes (`ruim`, `ok` ou `bom`), comparando dois modelos e aplicando o melhor deles em novos dados (`novos_clientes.csv`).

---

## 🧠 Etapas e Resultados (`main.ipynb`)

1. **Pré-processamento:** leitura de `clientes.csv` e codificação de colunas categóricas (`profissao`, `mix_credito` e `comportamento_pagamento`) com `LabelEncoder`.
2. **Treino e Teste:** remoção de `id_cliente` e `score_credito` das features e divisão com `train_test_split`.
3. **Comparação de modelos (`accuracy_score`):**
   - **Random Forest (`RandomForestClassifier`):** **82,8%** (`0.828`) — modelo escolhido
   - **KNN (`KNeighborsClassifier`):** **76,1%** (`0.76148`)
4. **Inferência:** previsão aplicada sobre a base `novos_clientes.csv`.

---

## ▶️ Como executar localmente

1. Clone o repositório e instale as dependências:
   ```bash
   git clone https://github.com/Apollonic/Machine_Learning_Python.git
   cd Machine_Learning_Python
   pip install pandas scikit-learn ipykernel
   ```
2. Abra `main.ipynb` no Jupyter Notebook ou VS Code e execute as células em sequência.

---

## 📄 Licença

Este projeto está sob a licença MIT.

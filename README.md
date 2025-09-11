# Projeto de Detecção de Phishing com Machine Learning

Este projeto foi desenvolvido como parte de uma atividade acadêmica de Inteligência Artificial. O objetivo é implementar e comparar três algoritmos de classificação para prever se um site é legítimo ou um site de phishing, com base em suas características.

---

## Critérios da Atividade

O projeto seguiu os seguintes critérios estabelecidos:

### Escolha de Dataset
* **Fonte:** UCI Machine Learning Repository.
* **Dataset:** [Phishing Websites Dataset](https://archive.ics.uci.edu/ml/datasets/phishing+websites).
* **Critérios:** O dataset é de classificação (legítimo vs. phishing), possui ~11.000 linhas e 30 features numéricas, atendendo a todos os requisitos.

### Preparação dos Dados
1.  **Carregamento:** O dataset (formato ARFF) foi carregado via URL usando `pandas`.
2.  **Exploração Inicial:** Foi realizada uma análise exploratória completa (`head`, `info`, `describe`, visualizações) em um notebook Jupyter (`analise_exploratoria.ipynb`).
3.  **Tratamento:** Verificou-se a ausência de dados nulos. A variável alvo foi mapeada de `{-1, 1}` para `{1, 0}`.
4.  **Divisão:** Os dados foram separados em features (X) e alvo (y) e, em seguida, divididos em conjuntos de treino (70%) e teste (30%).

### Modelagem
Foram treinados e comparados três algoritmos de classificação:
* `DecisionTreeClassifier`
* `KNeighborsClassifier`
* `LogisticRegression`

Cada modelo foi avaliado utilizando acurácia, matriz de confusão, precisão, recall e F1-score. Um gráfico comparativo de acurácias também foi gerado.

### Conclusão
Uma análise detalhada dos resultados foi incluída no notebook, respondendo qual modelo teve o melhor desempenho, se o resultado faz sentido e o que poderia ser feito para melhorar os modelos.

---

## Como Executar o Projeto

1.  **Clone o repositório:**
    ```bash
    git clone jjeancarlos/phishing_detection.git
    cd phishing_detection
    ```

2.  **Crie e ative o ambiente virtual:**
    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    ```

3.  **Instale as dependências:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Execute o script de treino:**
    ```bash
    python3 src/train_model.py
    ```

5.  **Para ver a análise exploratória, inicie o JupyterLab:**
    ```bash
    jupyter lab
    ```
    E abra o arquivo `notebooks/analise_exploratoria.ipynb`.

  

## Licença

Este projeto está licenciado sob a Licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

   _Jean Carlos 2025_
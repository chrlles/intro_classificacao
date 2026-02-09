# Classificação de Vendas de Carros Usados com Machine Learning

Este projeto explora o uso de algoritmos de classificação para prever se um carro será vendido ou não, com base em atributos como preço, ano do modelo e quilometragem anual.

## 🛠️ Tecnologias Utilizadas
* **Python**
* **Pandas**: Manipulação e tratamento de dados.
* **Scikit-learn**: Implementação de modelos de ML e pré-processamento.
* **Graphviz**: Visualização da árvore de decisão resultante.

## 📈 Fluxo do Projeto
1. **Feature Engineering**: Conversão de milhas para quilômetros e cálculo da idade do veículo.
2. **Baseline**: Estabelecimento de uma linha de base com o `DummyClassifier`.
3. **Escalonamento**: Uso do `StandardScaler` para normalizar os dados para modelos sensíveis à escala (como SVM).
4. **Modelagem**: Comparação entre `LinearSVC`, `SVC` (com kernel não linear) e `DecisionTreeClassifier`.
5. **Visualização**: Exportação da estrutura da Árvore de Decisão para entender as regras de negócio do modelo.

## 🚀 Como Executar
Basta clonar o repositório e executar o script Python ou o Notebook. Certifique-se de ter as bibliotecas instaladas:
`pip install pandas scikit-learn graphviz`

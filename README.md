# Análise de Insatisfação de Clientes da Olist

Projeto de análise de dados e aprendizado de máquina com o conjunto de dados público de e-commerce da Olist. O objetivo é entender **o que leva um cliente a dar uma avaliação ruim** e testar se é possível **prever pedidos com risco de nota baixa**.

Neste projeto, considera-se **cliente insatisfeito** aquele que deu nota 1 ou 2 na avaliação do pedido.

## Perguntas respondidas

1. Quais estados apresentam maior insatisfação dos clientes?
2. Atrasos nas entregas estão associados a avaliações ruins?
3. Qual é o perfil dos pedidos com avaliações negativas?
4. É possível treinar um modelo de aprendizado de máquina para identificar pedidos com maior risco de receber avaliações baixas?

## Dados

Conjunto de dados: [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle).

Tabelas utilizadas:

| Arquivo | Conteúdo |
|---|---|
| `olist_orders_dataset.csv` | pedidos, status e datas (99.441 linhas) |
| `olist_customers_dataset.csv` | localização dos clientes (99.441 linhas) |
| `olist_order_reviews_dataset.csv` | avaliações dos pedidos (99.224 linhas) |

As três tabelas foram unidas pelas colunas `customer_id` e `order_id`. Os arquivos CSV não estão neste repositório devido ao tamanho: baixe-os no Kaggle e coloque-os na mesma pasta do notebook.

## Principais resultados

**1. Estados.** Considerando apenas os estados com pelo menos 200 pedidos, Alagoas lidera, com 23,91% de avaliações negativas, seguido por Sergipe (21,78%) e Maranhão (21,72%).

**2. Atrasos.** Existe forte associação entre atraso na entrega e nota baixa.

| Entrega | Nota média | Avaliações negativas |
|---|---|---|
| No prazo | 4,29 | 9,28% |
| Atrasada | 2,27 | 62,41% |

**3. Perfil dos pedidos mal avaliados.**

- Levaram, em média, 19,7 dias para chegar, contra 10,9 dias dos pedidos bem avaliados.
- 32,40% deles chegaram fora do prazo, contra 2,87% entre os pedidos bem avaliados.
- Os pedidos que não chegaram ao status `delivered` apresentam taxas de insatisfação entre 50% e 92% (por exemplo, 92,57% em processamento e 84,76% em indisponíveis).

**4. Modelo de aprendizado de máquina.** Foram testados os modelos Random Forest e Gradient Boosting em 96.353 pedidos entregues, usando como variáveis o tempo de entrega, os dias de atraso e o estado do cliente. Os dados foram separados em 80% para treino e 20% para teste, com `random_state=42`.

| Modelo | ROC-AUC | Precisão (insatisfeito) | Revocação (insatisfeito) |
|---|---|---|---|
| Random Forest | 0,69 | 0,43 | 0,39 |
| Gradient Boosting | 0,70 | 0,37 | 0,41 |

No Random Forest, os dias de atraso (56,3%) e o tempo total de entrega (39,5%) concentram quase toda a importância.

## Limitações

- O modelo utiliza informações que só existem após a entrega. Por isso, ele prevê o risco de nota baixa logo após a entrega, antes de o cliente avaliar, e não no momento da compra.
- O desempenho é moderado (ROC-AUC de 0,70). A precisão para clientes insatisfeitos é de 43% no Random Forest e de 37% no Gradient Boosting, ou seja, a maioria dos alertas é falso positivo.
- Cerca de 68% dos clientes insatisfeitos receberam o pedido no prazo; portanto, o atraso não explica tudo. Fatores como a qualidade do produto podem ser investigados em trabalhos futuros, por exemplo, com os comentários das avaliações.

## Tecnologias

Python, pandas, NumPy, scikit-learn e Matplotlib, em notebook Jupyter.

## Como executar

1. Clone o repositório.
2. Baixe os três arquivos CSV no Kaggle e coloque-os na mesma pasta do notebook.
3. Instale as bibliotecas:

   ```bash
   pip install pandas numpy scikit-learn matplotlib jupyter
   ```

4. Abra e execute o notebook `analise_olist.ipynb`.

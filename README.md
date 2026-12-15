# Análise de Insatisfação de Clientes da Olist

Projeto de análise de dados e Machine Learning com o dataset público de e-commerce da Olist. O objetivo é entender **o que leva um cliente a dar uma avaliação ruim** e testar se é possível **prever pedidos com risco de nota baixa**.

Neste projeto, **cliente insatisfeito** é quem deu nota 1 ou 2 na avaliação do pedido.

## Perguntas respondidas

1. Quais estados apresentam maior insatisfação dos clientes?
2. Atrasos nas entregas estão associados a avaliações ruins?
3. Qual é o perfil dos pedidos com avaliações negativas?
4. É possível treinar um modelo de Machine Learning para identificar pedidos com maior risco de receber avaliações baixas?

## Dados

Dataset: [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle).

Tabelas utilizadas:

| Arquivo | Conteúdo |
|---|---|
| `olist_orders_dataset.csv` | pedidos, status e datas (99.441 linhas) |
| `olist_customers_dataset.csv` | localização dos clientes (99.441 linhas) |
| `olist_order_reviews_dataset.csv` | avaliações dos pedidos (99.224 linhas) |

As três tabelas foram unidas por `customer_id` e `order_id`. Os arquivos CSV não estão neste repositório por causa do tamanho: baixe no Kaggle e coloque na mesma pasta do notebook.

## Principais resultados

**1. Estados.** Considerando só estados com pelo menos 200 pedidos, Alagoas lidera com 23,91% de avaliações negativas, seguido por Sergipe (21,78%) e Maranhão (21,72%).

**2. Atrasos.** Há forte associação entre atraso e nota baixa.

| Entrega | Nota média | Avaliações negativas |
|---|---|---|
| No prazo | 4,29 | 9,28% |
| Atrasada | 2,27 | 62,41% |

**3. Perfil dos pedidos mal avaliados.**
- Levaram em média 19,7 dias para chegar, contra 10,9 dias dos bem avaliados.
- 32,40% deles chegaram fora do prazo, contra 2,87% entre os satisfeitos.
- Pedidos que não chegaram ao status `delivered` têm taxas de insatisfação entre 50% e 92% (por exemplo, 92,57% em processamento e 84,76% em indisponíveis).

**4. Modelo de Machine Learning.** Foram testados Random Forest e Gradient Boosting em 96.353 pedidos entregues, usando tempo de entrega, dias de atraso e estado do cliente (separação treino/teste de 80/20, `random_state=42`).

| Modelo | ROC-AUC | Precision (insatisfeito) | Recall (insatisfeito) |
|---|---|---|---|
| Random Forest | 0,69 | 0,43 | 0,39 |
| Gradient Boosting | 0,70 | 0,37 | 0,41 |

Os **dias de atraso (56,3%)** e o **tempo total de entrega (39,5%)** concentram quase toda a importância do modelo.

## Limitações

- O modelo usa informações que só existem após a entrega, então prevê o risco de nota baixa **logo após a entrega, antes de o cliente avaliar**, e não no momento da compra.
- O desempenho é moderado (ROC-AUC de 0,70): mais da metade dos alertas de insatisfação são falsos positivos.
- Cerca de 68% dos clientes insatisfeitos receberam o pedido no prazo, ou seja, o atraso não explica tudo. Fatores como qualidade do produto podem ser investigados em trabalhos futuros, por exemplo com os comentários das avaliações.

## Tecnologias

Python, pandas, NumPy, scikit-learn e Matplotlib, em notebook Jupyter.

## Como executar

1. Clone o repositório.
2. Baixe os três arquivos CSV no Kaggle e coloque na mesma pasta do notebook.
3. Instale as bibliotecas:

   ```bash
   pip install pandas numpy scikit-learn matplotlib jupyter
   ```

4. Abra e execute o notebook `analise_olist.ipynb`.

## Autor

**Caio Augusto Monteiro de Barros**, estudante de Ciência de Dados.

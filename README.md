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
|

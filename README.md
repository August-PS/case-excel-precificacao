# Precificação e conciliação de pagamentos em Excel

Case de e-commerce com dados fictícios, desenvolvido no Excel Online. O projeto responde a duas perguntas: quais pagamentos precisam de conferência e se um desconto mantém a margem mínima da operação.

## Como a planilha funciona

- **Pedidos e Pagamentos** contêm as bases de origem. Um pedido pode ter mais de um pagamento.
- **Conciliação** soma os pagamentos pelo código do pedido, compara o recebido com o previsto e classifica a diferença.
- **Simulador** calcula a margem sobre o preço com desconto, descontando o custo unitário e a taxa sobre a venda.
- **Resumo** reúne os indicadores de conciliação e a decisão de preço.

## Resultados da amostra

A conciliação identificou **5 casos conciliados e 4 pendências**. O saldo em aberto foi de **R$ 79,90**, sendo R$ 20,00 de um recebimento a menor e R$ 59,90 de um pedido sem pagamento. As outras duas pendências foram um recebimento acima do previsto e um pagamento sem pedido correspondente.

No cenário de preço, um produto de **R$ 100,00**, com custo unitário de **R$ 52,00** e taxa de venda de **8%**, apresentou margem de **34,22%** com desconto de **10%**. Com desconto de **20%**, a margem cai para **27%**.

## Recomendação

No cenário simulado, aplicar o desconto de **10%**, que mantém a margem acima da meta de **30%**. Para o fechamento financeiro, priorizar a conferência dos **R$ 79,90 em aberto** e investigar os recebimentos acima do previsto ou sem pedido antes de dar baixa.

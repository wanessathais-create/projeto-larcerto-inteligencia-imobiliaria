# LarCerto Inteligência Imobiliária

Projeto de análise de dados em Pandas que justifica a existência de uma empresa fictícia de consultoria imobiliária em São Paulo.

## Empresa fictícia

A **LarCerto Inteligência Imobiliária** ajuda compradores, corretores e investidores a decidir onde comprar, quanto pagar e como financiar, usando transações imobiliárias reais registradas — e não apenas preços pedidos em anúncios.

## Dataset

- **Fonte:** Kaggle — *Real Estate Transactions Sao Paulo - Brazil*, de Julio Torniero
- **Link:** https://www.kaggle.com/datasets/juliotorniero/real-estate-transactions-sao-paulo-brazil
- **Licença:** CC0 (domínio público)
- **Arquivo:** `transacoes_imobiliarias_sp.csv` (86.695 linhas e 17 colunas)

As colunas de identificação e endereço exato da base original foram removidas por privacidade. Foram mantidas as variáveis de mercado: distrito, tipo de transação, valor, data, financiamento, áreas, tipo do imóvel e ano de construção.

## Arquivo principal

`projeto_larcerto_inteligencia_imobiliaria.ipynb`

O notebook contém:

1. descrição dos dados (tipos, nulos e valores distintos);
2. tratamento de qualidade (datas, período, compra e venda, áreas plausíveis e extremos de preço por m²);
3. cinco perguntas respondidas com filtragens, agrupamentos, transformações e gráficos em Pandas/Matplotlib;
4. conclusão sobre por que a empresa fictícia existe, com limitações da análise.

## Principais achados

- 75.473 compras e vendas entre maio e outubro de 2022, cerca de R$ 46,4 bilhões transacionados.
- Preço mediano por m² de Pinheiros (cerca de R$ 7.409/m²) mais de três vezes o de Itaquera (cerca de R$ 2.145/m²).
- Apartamentos representam cerca de 66% das transações residenciais analisadas.
- Cerca de 56,1% das compras foram com recursos próprios; entre os financiados, o percentual mediano financiado fica em torno de 75% a 79% do valor do imóvel.
- Imóveis de 0 a 5 anos e imóveis pequenos (15–50 m²) têm o preço por m² mais alto.

## Como executar

Mantenha o arquivo `.ipynb` e o arquivo `.csv` na mesma pasta e execute as células em ordem em um ambiente com `pandas`, `numpy` e `matplotlib`.

# DESAFIO-2-
Desafio 2 do trilhas inova
Apresentação do Projeto – Análise Exploratória de Dados de um Supermercado
1. A base escolhida
Utilizei uma base de dados simulada de vendas de supermercado, contendo 1.200 registros e 9 colunas. Escolhi esse contexto porque permite analisar vendas, faturamento, dias de maior movimento e comportamento dos clientes.
2. As perguntas
Investiguei três perguntas:
- Qual dia da semana concentra mais pedidos?
- Qual categoria de produtos gera maior faturamento?
- O valor médio dos pedidos com cupom é diferente do valor médio dos pedidos sem cupom?
Escolhi essas perguntas porque elas ajudam um supermercado a identificar os dias de maior movimento, as categorias que geram mais receita e as diferenças entre compras com e sem cupons.
3. Preparação dos dados
Utilizei a biblioteca Pandas para carregar e organizar os dados. Verifiquei as dimensões da base, os tipos de dados, os valores ausentes e as duplicidades. Não encontrei valores ausentes nem registros duplicados, então não precisei excluir ou preencher informações.
4. Análise
Pergunta 1 – Qual dia concentra mais pedidos?
pedidos_por_dia = df['dia_semana'].value_counts()print(pedidos_por_dia)
Resultado: sexta-feira apresentou a maior quantidade, com 187 pedidos.

Pergunta 2 – Qual categoria gera maior faturamento?
faturamento = df.groupby('categoria')['valor_total'].sum()print(faturamento.sort_values(ascending=False))
Resultado: a categoria Mercearia apresentou o maior faturamento, com R$ 46.009,96.

Pergunta 3 – Existe diferença entre pedidos com e sem cupom?
medias = df.groupby('cupom')['valor_total'].mean()print(medias)
Resultado: pedidos com cupom tiveram valor médio de R$ 140,36, enquanto pedidos sem cupom tiveram média de R$ 59,98.
5. Estatística e visualizações
Calculei a média, a mediana e o desvio-padrão para compreender o comportamento dos valores das compras.
- Média geral: R$ 99,64.
- Mediana: R$ 73,12.
- Desvio-padrão: R$ 82,87.
Os gráficos me ajudaram a comparar os dias da semana e as categorias, facilitando a identificação dos maiores resultados.
6. Teste de hipótese
Comparei os valores médios dos pedidos com cupom e sem cupom utilizando o teste t de Welch.
- H0: não existe diferença entre as médias dos dois grupos.
- H1: existe diferença entre as médias dos dois grupos.
- Valor-p: aproximadamente 1,17 × 10⁻⁶⁷.
Como o valor-p é menor que 0,05, rejeitei a hipótese nula. Isso indica uma diferença estatisticamente significativa entre as médias dos grupos.
7. Conclusões
Concluí que sexta-feira foi o dia com mais pedidos, Mercearia foi a categoria com maior faturamento e os pedidos com cupom apresentaram maior valor médio. Esses resultados podem ajudar na organização das vendas e no planejamento comercial. Como utilizei uma base simulada, os resultados não representam necessariamente o comportamento real dos consumidores.
8. Reflexão
O que ficou mais fácil em Python do que em uma planilha?

Percebi que o Python facilitou a limpeza, organização, filtragem e análise dos dados. Também consegui automatizar cálculos estatísticos e gerar gráficos com mais facilidade.

Como dividi o trabalho?

Realizei o projeto individualmente, organizando o trabalho em etapas: preparação da base, análise dos dados, criação dos gráficos, aplicação do teste estatístico e elaboração do relatório final.

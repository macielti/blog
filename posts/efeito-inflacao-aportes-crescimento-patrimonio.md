Title: Efeito da inflação sobre aportes mensais na fase de crescimento do patrimônio
Date: 2026-12-13
Tags: Investimentos,Inflação,Crescimento de Patrimônio

> *Warning*: o uso de inteligência artificial generativa se limitou à geração de código para as simulações e indicação de correções pontuais para que o texto siga as normas do português brasileiro.

No *post* anterior (https://brunolab.dev.br/juros-compostos-formula-mcit) falei sobre o impacto dos juros compostos no processo de investimento para o longo prazo na fase de crescimento do patrimônio até o momento de consumo dos recursos gerados.

O *post* anterior contém projeções considerando cenários e valores específicos. Um dos exemplos simula o resultado de se investir R$ 1.000,00 todos os meses durante 30 anos começando do absoluto zero e aplicando 8% de taxa de rendimento médio anual (sob efeito dos juros compostos).

> A taxa de rendimento de 8% foi escolhida de forma a estimar o rendimento real, já considerando a perda de valor causada pela inflação ao longo do tempo. Então os R$ 1.588.675 totais resultantes da simulação no *post* anterior representam o valor real já corroído pela inflação. O montante resultante no final do período de 30 anos tem o mesmo poder de compra hoje, sendo o valor nominal maior do que o resultado da projeção.

Mas, apesar de o produto da simulação estar correto e ancorado na realidade considerando um cenário mais conservador em que é mais provável que o resultado real supere a projeção, a informação do efeito da inflação sobre o aporte mensal ficou oculta. É preciso entender o quanto é necessário suplementar para que os R$ 1.000,00 tenham o mesmo valor durante toda a janela de 30 anos (tempo aplicado como parâmetro para o exemplo apresentado no *post* anterior).
### Metodologia para a projeção da simulação da inflação durante toda a janela de 30 anos

O principal desafio é estimar como a inflação pode se comportar dentro da janela de 30 anos. O nível de dificuldade aumenta quando consideramos cenários externos inesperados e fora do nosso controle, como foi o caso da pandemia de COVID-19, que fez a inflação anual saltar de 4,52% em 2020 para 10,06% em 2021.

![Histórico de inflação anual no Brasil](images/efeito-inflacao-aportes-crescimento-patrimonio/Pasted%20image%2020261205115457.png)

> A história não se repete, mas rima por vezes.
> Mark Twain

Vamos utilizar os dados históricos da inflação anual para projetar possíveis cenários na janela dos próximos 30 anos para o cálculo do impacto sobre os aportes mensais destinados aos investimentos. Vale lembrar que o foco das simulações é projetar cenários mais realistas aplicando um viés pessimista.

Deixaremos de fora o *outlier* do ano de 1995, que foi de 22,41%, em meio à implementação do Plano Real. Em um cenário de recuperação de um período de hiperinflação, a suplementação dos aportes mensais é o menor dos nossos problemas. A partir dos valores restantes, trabalharemos com três cenários compostos por três respectivas faixas de variação da inflação: o primeiro consistindo na média dos valores acima da mediana, o segundo contemplando a média dos valores abaixo da mediana e o terceiro contemplando o valor da média total.

![Cenários de inflação para os próximos 30 anos](images/efeito-inflacao-aportes-crescimento-patrimonio/Pasted%20image%2020261213174058.png)

Considerando o cenário mais pessimista com a inflação anual na casa dos quase 8%, no ano 30 precisaríamos aportar quase R$ 10.000,00 para que o valor representasse o mesmo poder de compra dos R$ 1.000,00 do primeiro ano. Já usando como base um cenário mais próximo do que temos hoje (acumulado de 4,82% nos últimos 12 meses segundo o IBGE), seria necessário suplementar o aporte mensal até atingir o valor de R$ 3.591,48.

No cenário mais otimista, o valor do aporte mensal precisa ser triplicado. O impacto da inflação sobre os aportes mensais não deve ser desprezado. Mas devemos levar em consideração a evolução de carreira e, consequentemente, os aumentos no valor do salário, o que implica mais margem para suplementação dos aportes de forma que até mesmo supere o valor reajustado pela inflação. Também levemos em conta os dividendos e eventuais juros sobre capital próprio como suplementação dos aportes recorrentes.
### Fontes
- CARNEIRO, Ricardo. A inflação brasileira na pandemia. **Le Monde Diplomatique Brasil**, São Paulo, 17 set. 2021. Disponível em: [https://diplomatique.org.br/a-inflacao-brasileira-na-pandemia/](https://diplomatique.org.br/a-inflacao-brasileira-na-pandemia/). Acesso em: 3 dez. 2026.
- LAMEIRAS, Maria Andréia Parente; CARVALHO, Sandro Sacchet de; SOUZA JÚNIOR, José Ronaldo de Castro. Inflação por faixa de renda. **Carta de Conjuntura**, [Brasília]: Ipea, n. 37, nota técnica 2, 4. trim. 2017. 8 p. Disponível em: [https://repositorio.ipea.gov.br/server/api/core/bitstreams/e23699d6-8475-4014-b570-6c4a99c95c65/content](https://repositorio.ipea.gov.br/server/api/core/bitstreams/e23699d6-8475-4014-b570-6c4a99c95c65/content). Acesso em: 5 dez. 2026.
- INSTITUTO BRASILEIRO DE GEOGRAFIA E ESTATÍSTICA (IBGE). **Índice Nacional de Preços ao Consumidor Amplo – IPCA**: séries históricas. Rio de Janeiro: IBGE, [2026]. Disponível em: [https://www.ibge.gov.br/estatisticas/economicas/precos-e-custos/9256-indice-nacional-de-precos-ao-consumidor-amplo.html?t=series-historicas](https://www.ibge.gov.br/estatisticas/economicas/precos-e-custos/9256-indice-nacional-de-precos-ao-consumidor-amplo.html?t=series-historicas). Acesso em: 5 dez. 2026.
- BANCO CENTRAL DO BRASIL (BCB). **Plano Real**. Brasília: BCB, [2026]. Disponível em: [https://www.bcb.gov.br/controleinflacao/planoreal](https://www.bcb.gov.br/controleinflacao/planoreal). Acesso em: 5 dez. 2026.
- MACIEL, Bruno do Nascimento. **Juros compostos**: simulações. [S. l.]: Google Colab, 2026. 1 notebook Jupyter. Disponível em: [https://colab.research.google.com/drive/1fMxFiT7ai9RtoykpsAXYrFkJ8XKnU2dM](https://colab.research.google.com/drive/1fMxFiT7ai9RtoykpsAXYrFkJ8XKnU2dM). Acesso em: 13 dez. 2026.
- MACIEL, Bruno do Nascimento. M = C * (1 + i)^t. **Bruno Nascimento's blog**, [S. l.], 28 nov. 2026. Disponível em: [https://brunolab.dev.br/juros-compostos-formula-mcit](https://brunolab.dev.br/juros-compostos-formula-mcit). Acesso em: 13 dez. 2026.

# Glossário

> [Passos da Metodologia](#passos-da-metodologia)

> 1. [Seleção](#seleção)

> 2. [Pré-processamento](#pré-processamento)

> 3. [Transformação](#transformação)

> 4. [Mineração](#mineração)

> [Outros Códigos](#outros-códigos)

> 1. [facade](#facade)

> 2. [utils](#utils)

# Passos da Metodologia
## Seleção
### Selection - Pt 1
[source](https://github.com/PedroAntonioFS/Estudo-ML-e-Acoes/blob/dev/Selection%20-%20Pt%201.ipynb)

A partir dos ativos fornecidos, um algoritmo foi aplicado para coletar dados fundamentalistas do website Status Invest.

Arquivos de entrada
nome                |descrição                                                          |
--------------------|-------------------------------------------------------------------|
Tickers_Bovespa.xlsx|Contém Tickers de Ações e Bdrs possivelmente disponíveis na Bovespa|


Arquivos de saída
nome                     |descrição                                                                                   |
-------------------------|--------------------------------------------------------------------------------------------|
dados_fudamentalistas.csv|Contém dados fundamentalistas de Ações e Bdrs dispoíveis na Bovespa                         |
dados_intermediarios.csv |Contém os mesmos dados de Tickers_Bovespa.xlsx, porém formatados em uma tabela bidimensional|

### Selection - Pt 2
[source](https://github.com/PedroAntonioFS/Estudo-ML-e-Acoes/blob/dev/Selection%20-%20Pt%202.ipynb)

A partir dos ativos fornecidos, um algoritmo foi aplicada para coletar cotações históricas do website Yahoo Finance.

Arquivos de entrada
nome                    |descrição                                                                                               |
------------------------|---------------------------------------------------------------------------------------------------------|
dados_intermediarios.csv|Contém Tickers de Ações e Bdrs possivelmente disponíveis na Bovespa dispostos em uma tabela bidimensional|

Arquivos de saída
nome                   |descrição                                                        |
-----------------------|-----------------------------------------------------------------|
cotacoes_historicas.csv|Contém cotações históricas de Ações e Bdrs disponíveis na Bovespa|

## Pré-processamento
### Preprocessing
[source](https://github.com/PedroAntonioFS/Estudo-ML-e-Acoes/blob/dev/Preprocessing.ipynb)

No algoritmo, foram aplicadas: 
1. A colunas com valores númericos que estavam em formato _object_ foram convertidos em _float64_ ou _int64_;
2. A coluna "Date" foi convertido do formato _object_ para _datetime64_;
3. Registros com mais de 50% de valores nulos foram removidos;
4. Colunas com mais de 50% de valores nulos foram removidos;
5. Demais valores nulos remanescentes foram preenchidos com a média por coluna.

Arquivos de entrada
nome                    |descrição                                                                                                |
------------------------|---------------------------------------------------------------------------------------------------------|
dados_intermediarios.csv|Contém Tickers de Ações e Bdrs possivelmente disponíveis na Bovespa dispostos em uma tabela bidimensional|
cotacoes_historicas.csv |Contém cotações históricas de Ações e Bdrs disponíveis na Bovespa                                        |

Arquivos de saída
nome                       |descrição                                          |
---------------------------|---------------------------------------------------|
preprocessing_result_CH.csv|Contém a base de cotações históricas pré-processada|
preprocessing_result_DF.csv|Contém os dados fundamentalistas pré-processados   |


## Transformação
### Transformation
[source](https://github.com/PedroAntonioFS/Estudo-ML-e-Acoes/blob/dev/Transformation.ipynb)

No algoritmo, foram aplicadas:
1. Remoção dos registros na base com dados fundamentalistas do ano de 2022;
2. A base de dados com cotações históricas e a base com dados fundamentalistas foram mescladas;
3. A base resultante do passo anterior foi mesclada com a cotação após 1 ano de cada registro de ação. Foram criadas outras bases com 2, 3, 4, 5 e 10  anos, mas ao final não houve registros com cotações após 10 anos. Uma única formada pela união de todas também foi criada;
4. Foi mantido apenas 1 registro para cada combinação única de ticker e ano. Os registros com o menor mês de cada ano contém os valores mantidos;
5. Colunas "Year", "Month" e "Ticker" foram removidas;
6. "Tipo" foi utilizada para criar 2 colunas com valores '0' ou '1' baseado nos possíveis valores desse atributo, "acoes" ou "bdr". Em seguida, foi removida;
7. Foi criado um atributo com seguinte valor: redimentos em X anos + 100%;
8. O atributo citado foi discretiza.

Arquivos de entrada
nome                       |descrição                                          |
---------------------------|---------------------------------------------------|
preprocessing_result_CH.csv|Contém a base de cotações históricas pré-processada|
preprocessing_result_DF.csv|Contém os dados fundamentalistas pré-processados   |

Arquivos de saída
nome                                    |descrição                                                                                               |
----------------------------------------|--------------------------------------------------------------------------------------------------------|
transformation_result_SD.csv            |Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 1, 2, 3, 4 e 5
                                         anos                                                                                                    |
transformation_result_1_year_SD.csv     |Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 1 ano           |
transformation_result_2_year_SD.csv     |Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 2 anos          |
transformation_result_3_year_SD.csv     |Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 3 anos          |
transformation_result_4_year_SD.csv     |Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 4 anos          |
transformation_result_5_year_SD.csv     |Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 5 anos          |
transformation_result_disc_SD.csv       |Contém os dados de transformation_result_SD.csv, porém com uma discretização sobre o redimento calculado|
transformation_result_disc_1_year_SD.csv|Contém os dados de transformation_result_1_year_SD.csv, porém com uma discretização sobre o redimento
                                         calculado                                                                                               |
transformation_result_disc_2_year_SD.csv|Contém os dados de transformation_result_2_year_SD.csv, porém com uma discretização sobre o redimento
                                         calculado                                                                                               |
transformation_result_disc_3_year_SD.csv|Contém os dados de transformation_result_3_year_SD.csv, porém com uma discretização sobre o redimento
                                         calculado                                                                                               |
transformation_result_disc_4_year_SD.csv|Contém os dados de transformation_result_4_year_SD.csv, porém com uma discretização sobre o redimento
                                         calculado                                                                                               |
transformation_result_disc_5_year_SD.csv|Contém os dados de transformation_result_5_year_SD.csv, porém com uma discretização sobre o redimento
                                         calculado                                                                                               |

## Mineração
## Data Mining - Supervised Learning
[source](https://github.com/PedroAntonioFS/Estudo-ML-e-Acoes/blob/dev/Data%20Mining%20-%20Supervised%20Learning.ipynb)

Contém a aplicação do algoritmo Árvore de Decisão em conjunto com uma validação cruzada e uma seleção dos atributos mais significativos.

Arquivos de entrada
nome                               |descrição                                                                                                  |
-----------------------------------|-----------------------------------------------------------------------------------------------------------|
transformation_result_SD.csv       |Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 1, 2, 3, 4 e 5 anos|
transformation_result_1_year_SD.csv|Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 1 ano              |
transformation_result_2_year_SD.csv|Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 2 anos             |
transformation_result_3_year_SD.csv|Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 3 anos             |
transformation_result_4_year_SD.csv|Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 4 anos             |
transformation_result_5_year_SD.csv|Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 5 anos             |


Arquivos de saída
nome       |descrição                                                                                                                               |
-----------|----------------------------------------------------------------------------------------------------------------------------------------|
tree.jpeg  |Contém a representação gráfica da árvore de decisão obtida no treinamento com as contações correntes e cotações após 1, 2, 3, 4 e 5 anos|
tree_1.jpeg|Contém a representação gráfica da árvore de decisão obtida no treinamento com as contações correntes e cotações após 1 ano              |
tree_2.jpeg|Contém a representação gráfica da árvore de decisão obtida no treinamento com as contações correntes e cotações após 2 anos             |
tree_3.jpeg|Contém a representação gráfica da árvore de decisão obtida no treinamento com as contações correntes e cotações após 3 anos             |
tree_4.jpeg|Contém a representação gráfica da árvore de decisão obtida no treinamento com as contações correntes e cotações após 4 anos             |
tree_5.jpeg|Contém a representação gráfica da árvore de decisão obtida no treinamento com as contações correntes e cotações após 5 anos             |

## Data Mining - Unsupervised Learning
[source](https://github.com/PedroAntonioFS/Estudo-ML-e-Acoes/blob/dev/Data%20Mining%20-%20Unsupervised%20Learning.ipynb)

Contém a aplicação do algoritmo KMeans.

Arquivos de entrada
nome                               |descrição                                                                                     |
-----------------------------------|----------------------------------------------------------------------------------------------|
transformation_result_1_year_SD.csv|Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 1 ano |
transformation_result_2_year_SD.csv|Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 2 anos|
transformation_result_3_year_SD.csv|Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 3 anos|
transformation_result_4_year_SD.csv|Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 4 anos|
transformation_result_5_year_SD.csv|Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 5 anos|


Arquivos de saída
nome                                |descrição                                                                                |
------------------------------------|-----------------------------------------------------------------------------------------|
Unsurpevised_plots/1_year_plt_1.jpg |Contém o gráfico de dispersão com as cotação após 1 ano e P/L                            |
Unsurpevised_plots/1_year_plt_2.jpg |Contém o gráfico de dispersão com as cotação após 1 ano e P/VP                           |
Unsurpevised_plots/1_year_plt_3.jpg |Contém o gráfico de dispersão com as cotação após 1 ano e EV/EBITDA                      |
Unsurpevised_plots/1_year_plt_4.jpg |Contém o gráfico de dispersão com as cotação após 1 ano e EV/EBIT                        |
Unsurpevised_plots/1_year_plt_5.jpg |Contém o gráfico de dispersão com as cotação após 1 ano e P/EBIT                         |
Unsurpevised_plots/1_year_plt_6.jpg |Contém o gráfico de dispersão com as cotação após 1 ano e VPA                            |
Unsurpevised_plots/1_year_plt_7.jpg |Contém o gráfico de dispersão com as cotação após 1 ano e P/ATIVO                        |
Unsurpevised_plots/1_year_plt_8.jpg |Contém o gráfico de dispersão com as cotação após 1 ano e LPA                            |
Unsurpevised_plots/1_year_plt_9.jpg |Contém o gráfico de dispersão com as cotação após 1 ano e P/SR                           |
Unsurpevised_plots/1_year_plt_10.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e P/CAP.GIRO                     |
Unsurpevised_plots/1_year_plt_11.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e P/ATIVO CIRC. LIQ.             |
Unsurpevised_plots/1_year_plt_12.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e Dív. líquida/PL                |
Unsurpevised_plots/1_year_plt_13.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e Dív. líquida/EBITDA            |
Unsurpevised_plots/1_year_plt_14.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e Dív. líquida/EBIT              |
Unsurpevised_plots/1_year_plt_15.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e PL/Ativos                      |
Unsurpevised_plots/1_year_plt_16.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e Passivos/Ativos                |
Unsurpevised_plots/1_year_plt_17.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e Liq. corrente                  |
Unsurpevised_plots/1_year_plt_18.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e M. Bruta                       |
Unsurpevised_plots/1_year_plt_19.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e M. EBITDA                      |
Unsurpevised_plots/1_year_plt_20.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e M. EBIT                        |
Unsurpevised_plots/1_year_plt_21.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e M. Líquida                     |
Unsurpevised_plots/1_year_plt_22.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e ROE                            |
Unsurpevised_plots/1_year_plt_23.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e ROA                            |
Unsurpevised_plots/1_year_plt_24.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e ROIC                           |
Unsurpevised_plots/1_year_plt_25.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e Giros ativos                   |
Unsurpevised_plots/1_year_plt_26.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e CAGR Receitas 5 anos           |
Unsurpevised_plots/1_year_plt_27.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e CAGR Lucros 5 anos             |
Unsurpevised_plots/1_year_plt_28.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e indicação se o ativo é uma ação|
Unsurpevised_plots/1_year_plt_29.jpg|Contém o gráfico de dispersão com as cotação após 1 ano e indicação se o ativo é um bdr  |
Unsurpevised_plots/2_year_plt_1.jpg |Contém o gráfico de dispersão com as cotação após 2 ano e P/L                            |
Unsurpevised_plots/2_year_plt_2.jpg |Contém o gráfico de dispersão com as cotação após 2 ano e P/VP                           |
Unsurpevised_plots/2_year_plt_3.jpg |Contém o gráfico de dispersão com as cotação após 2 ano e EV/EBITDA                      |
Unsurpevised_plots/2_year_plt_4.jpg |Contém o gráfico de dispersão com as cotação após 2 ano e EV/EBIT                        |
Unsurpevised_plots/2_year_plt_5.jpg |Contém o gráfico de dispersão com as cotação após 2 ano e P/EBIT                         |
Unsurpevised_plots/2_year_plt_6.jpg |Contém o gráfico de dispersão com as cotação após 2 ano e VPA                            |
Unsurpevised_plots/2_year_plt_7.jpg |Contém o gráfico de dispersão com as cotação após 2 ano e P/ATIVO                        |
Unsurpevised_plots/2_year_plt_8.jpg |Contém o gráfico de dispersão com as cotação após 2 ano e LPA                            |
Unsurpevised_plots/2_year_plt_9.jpg |Contém o gráfico de dispersão com as cotação após 2 ano e P/SR                           |
Unsurpevised_plots/2_year_plt_10.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e P/CAP.GIRO                     |
Unsurpevised_plots/2_year_plt_11.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e P/ATIVO CIRC. LIQ.             |
Unsurpevised_plots/2_year_plt_12.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e Dív. líquida/PL                |
Unsurpevised_plots/2_year_plt_13.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e Dív. líquida/EBITDA            |
Unsurpevised_plots/2_year_plt_14.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e Dív. líquida/EBIT              |
Unsurpevised_plots/2_year_plt_15.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e PL/Ativos                      |
Unsurpevised_plots/2_year_plt_16.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e Passivos/Ativos                |
Unsurpevised_plots/2_year_plt_17.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e Liq. corrente                  |
Unsurpevised_plots/2_year_plt_18.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e M. Bruta                       |
Unsurpevised_plots/2_year_plt_19.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e M. EBITDA                      |
Unsurpevised_plots/2_year_plt_20.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e M. EBIT                        |
Unsurpevised_plots/2_year_plt_21.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e M. Líquida                     |
Unsurpevised_plots/2_year_plt_22.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e ROE                            |
Unsurpevised_plots/2_year_plt_23.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e ROA                            |
Unsurpevised_plots/2_year_plt_24.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e ROIC                           |
Unsurpevised_plots/2_year_plt_25.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e Giros ativos                   |
Unsurpevised_plots/2_year_plt_26.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e CAGR Receitas 5 anos           |
Unsurpevised_plots/2_year_plt_27.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e CAGR Lucros 5 anos             |
Unsurpevised_plots/2_year_plt_28.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e indicação se o ativo é uma ação|
Unsurpevised_plots/2_year_plt_29.jpg|Contém o gráfico de dispersão com as cotação após 2 ano e indicação se o ativo é um bdr  |
Unsurpevised_plots/3_year_plt_1.jpg |Contém o gráfico de dispersão com as cotação após 3 ano e P/L                            |
Unsurpevised_plots/3_year_plt_2.jpg |Contém o gráfico de dispersão com as cotação após 3 ano e P/VP                           |
Unsurpevised_plots/3_year_plt_3.jpg |Contém o gráfico de dispersão com as cotação após 3 ano e EV/EBITDA                      |
Unsurpevised_plots/3_year_plt_4.jpg |Contém o gráfico de dispersão com as cotação após 3 ano e EV/EBIT                        |
Unsurpevised_plots/3_year_plt_5.jpg |Contém o gráfico de dispersão com as cotação após 3 ano e P/EBIT                         |
Unsurpevised_plots/3_year_plt_6.jpg |Contém o gráfico de dispersão com as cotação após 3 ano e VPA                            |
Unsurpevised_plots/3_year_plt_7.jpg |Contém o gráfico de dispersão com as cotação após 3 ano e P/ATIVO                        |
Unsurpevised_plots/3_year_plt_8.jpg |Contém o gráfico de dispersão com as cotação após 3 ano e LPA                            |
Unsurpevised_plots/3_year_plt_9.jpg |Contém o gráfico de dispersão com as cotação após 3 ano e P/SR                           |
Unsurpevised_plots/3_year_plt_10.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e P/CAP.GIRO                     |
Unsurpevised_plots/3_year_plt_11.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e P/ATIVO CIRC. LIQ.             |
Unsurpevised_plots/3_year_plt_12.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e Dív. líquida/PL                |
Unsurpevised_plots/3_year_plt_13.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e Dív. líquida/EBITDA            |
Unsurpevised_plots/3_year_plt_14.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e Dív. líquida/EBIT              |
Unsurpevised_plots/3_year_plt_15.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e PL/Ativos                      |
Unsurpevised_plots/3_year_plt_16.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e Passivos/Ativos                |
Unsurpevised_plots/3_year_plt_17.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e Liq. corrente                  |
Unsurpevised_plots/3_year_plt_18.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e M. Bruta                       |
Unsurpevised_plots/3_year_plt_19.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e M. EBITDA                      |
Unsurpevised_plots/3_year_plt_20.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e M. EBIT                        |
Unsurpevised_plots/3_year_plt_21.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e M. Líquida                     |
Unsurpevised_plots/3_year_plt_22.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e ROE                            |
Unsurpevised_plots/3_year_plt_23.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e ROA                            |
Unsurpevised_plots/3_year_plt_24.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e ROIC                           |
Unsurpevised_plots/3_year_plt_25.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e Giros ativos                   |
Unsurpevised_plots/3_year_plt_26.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e CAGR Receitas 5 anos           |
Unsurpevised_plots/3_year_plt_27.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e CAGR Lucros 5 anos             |
Unsurpevised_plots/3_year_plt_28.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e indicação se o ativo é uma ação|
Unsurpevised_plots/3_year_plt_29.jpg|Contém o gráfico de dispersão com as cotação após 3 ano e indicação se o ativo é um bdr  |
Unsurpevised_plots/4_year_plt_1.jpg |Contém o gráfico de dispersão com as cotação após 4 ano e P/L                            |
Unsurpevised_plots/4_year_plt_2.jpg |Contém o gráfico de dispersão com as cotação após 4 ano e P/VP                           |
Unsurpevised_plots/4_year_plt_3.jpg |Contém o gráfico de dispersão com as cotação após 4 ano e EV/EBITDA                      |
Unsurpevised_plots/4_year_plt_4.jpg |Contém o gráfico de dispersão com as cotação após 4 ano e EV/EBIT                        |
Unsurpevised_plots/4_year_plt_5.jpg |Contém o gráfico de dispersão com as cotação após 4 ano e P/EBIT                         |
Unsurpevised_plots/4_year_plt_6.jpg |Contém o gráfico de dispersão com as cotação após 4 ano e VPA                            |
Unsurpevised_plots/4_year_plt_7.jpg |Contém o gráfico de dispersão com as cotação após 4 ano e P/ATIVO                        |
Unsurpevised_plots/4_year_plt_8.jpg |Contém o gráfico de dispersão com as cotação após 4 ano e LPA                            |
Unsurpevised_plots/4_year_plt_9.jpg |Contém o gráfico de dispersão com as cotação após 4 ano e P/SR                           |
Unsurpevised_plots/4_year_plt_10.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e P/CAP.GIRO                     |
Unsurpevised_plots/4_year_plt_11.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e P/ATIVO CIRC. LIQ.             |
Unsurpevised_plots/4_year_plt_12.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e Dív. líquida/PL                |
Unsurpevised_plots/4_year_plt_13.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e Dív. líquida/EBITDA            |
Unsurpevised_plots/4_year_plt_14.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e Dív. líquida/EBIT              |
Unsurpevised_plots/4_year_plt_15.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e PL/Ativos                      |
Unsurpevised_plots/4_year_plt_16.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e Passivos/Ativos                |
Unsurpevised_plots/4_year_plt_17.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e Liq. corrente                  |
Unsurpevised_plots/4_year_plt_18.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e M. Bruta                       |
Unsurpevised_plots/4_year_plt_19.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e M. EBITDA                      |
Unsurpevised_plots/4_year_plt_20.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e M. EBIT                        |
Unsurpevised_plots/4_year_plt_21.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e M. Líquida                     |
Unsurpevised_plots/4_year_plt_22.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e ROE                            |
Unsurpevised_plots/4_year_plt_23.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e ROA                            |
Unsurpevised_plots/4_year_plt_24.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e ROIC                           |
Unsurpevised_plots/4_year_plt_25.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e Giros ativos                   |
Unsurpevised_plots/4_year_plt_26.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e CAGR Receitas 5 anos           |
Unsurpevised_plots/4_year_plt_27.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e CAGR Lucros 5 anos             |
Unsurpevised_plots/4_year_plt_28.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e indicação se o ativo é uma ação|
Unsurpevised_plots/4_year_plt_29.jpg|Contém o gráfico de dispersão com as cotação após 4 ano e indicação se o ativo é um bdr  |
Unsurpevised_plots/5_year_plt_1.jpg |Contém o gráfico de dispersão com as cotação após 5 ano e P/L                            |
Unsurpevised_plots/5_year_plt_2.jpg |Contém o gráfico de dispersão com as cotação após 5 ano e P/VP                           |
Unsurpevised_plots/5_year_plt_3.jpg |Contém o gráfico de dispersão com as cotação após 5 ano e EV/EBITDA                      |
Unsurpevised_plots/5_year_plt_4.jpg |Contém o gráfico de dispersão com as cotação após 5 ano e EV/EBIT                        |
Unsurpevised_plots/5_year_plt_5.jpg |Contém o gráfico de dispersão com as cotação após 5 ano e P/EBIT                         |
Unsurpevised_plots/5_year_plt_6.jpg |Contém o gráfico de dispersão com as cotação após 5 ano e VPA                            |
Unsurpevised_plots/5_year_plt_7.jpg |Contém o gráfico de dispersão com as cotação após 5 ano e P/ATIVO                        |
Unsurpevised_plots/5_year_plt_8.jpg |Contém o gráfico de dispersão com as cotação após 5 ano e LPA                            |
Unsurpevised_plots/5_year_plt_9.jpg |Contém o gráfico de dispersão com as cotação após 5 ano e P/SR                           |
Unsurpevised_plots/5_year_plt_10.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e P/CAP.GIRO                     |
Unsurpevised_plots/5_year_plt_11.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e P/ATIVO CIRC. LIQ.             |
Unsurpevised_plots/5_year_plt_12.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e Dív. líquida/PL                |
Unsurpevised_plots/5_year_plt_13.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e Dív. líquida/EBITDA            |
Unsurpevised_plots/5_year_plt_14.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e Dív. líquida/EBIT              |
Unsurpevised_plots/5_year_plt_15.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e PL/Ativos                      |
Unsurpevised_plots/5_year_plt_16.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e Passivos/Ativos                |
Unsurpevised_plots/5_year_plt_17.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e Liq. corrente                  |
Unsurpevised_plots/5_year_plt_18.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e M. Bruta                       |
Unsurpevised_plots/5_year_plt_19.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e M. EBITDA                      |
Unsurpevised_plots/5_year_plt_20.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e M. EBIT                        |
Unsurpevised_plots/5_year_plt_21.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e M. Líquida                     |
Unsurpevised_plots/5_year_plt_22.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e ROE                            |
Unsurpevised_plots/5_year_plt_23.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e ROA                            |
Unsurpevised_plots/5_year_plt_24.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e ROIC                           |
Unsurpevised_plots/5_year_plt_25.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e Giros ativos                   |
Unsurpevised_plots/5_year_plt_26.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e CAGR Receitas 5 anos           |
Unsurpevised_plots/5_year_plt_27.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e CAGR Lucros 5 anos             |
Unsurpevised_plots/5_year_plt_28.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e indicação se o ativo é uma ação|
Unsurpevised_plots/5_year_plt_29.jpg|Contém o gráfico de dispersão com as cotação após 5 ano e indicação se o ativo é um bdr  |

## Data Mining - Deep Learning
[source](https://github.com/PedroAntonioFS/Estudo-ML-e-Acoes/blob/dev/Data%20Mining%20-%20Deep%20Learning.ipynb)

Contém a aplicação de um algoritmo de rede neural.

Arquivos de entrada
nome                        |descrição                                                                                                  |
----------------------------|-----------------------------------------------------------------------------------------------------------|
transformation_result_SD.csv|Contém a base com dados fundamentalistas cotações correntes de cada ano e cotações após 1, 2, 3, 4 e 5 anos|

# Outros Códigos
## facade
[source](https://github.com/PedroAntonioFS/Estudo-ML-e-Acoes/blob/dev/facade.py)
### classes
#### SeleniumFacade
~~~python
class SeleniumFacade
~~~
Fachada para rotinas do Selenium. Seus métodos são estáticos.

> métodos

* open_with_firefox
~~~python
@staticmethod
def open_with_firefox(driver_path='C:\Windows')
~~~
Cria uma WebDriver para o navegador Firefox, além de especificar "--headless" nas opções.

Parâmetros
nome       |descrição                                        |tipo
-----------|-------------------------------------------------|----
driver_path|Diretório que contém o executável geckodriver.exe|string

Retorna
tipo     |descrição
---------|---------
WebDriver|Para acesso usando Firefox

* get
~~~python
@staticmethod
def get(driver, url)
~~~
Usa o WebDriver para acessar um determinado URL

Parâmetros
nome  |descrição                           |tipo
------|------------------------------------|----
driver|WebDriver para acesso usando Firefox|WebDriver
url   |Endereço URL da página desejada     |string
		
* close
~~~python
@staticmethod
def close(driver)
~~~
Finaliza o WebDriver

Parâmetros
nome  |descrição                           |tipo
------|------------------------------------|----
driver|WebDriver para acesso usando Firefox|WebDriver

* click_button
~~~python
@staticmethod
def click_button(section, xpath)
~~~
Clica em um botão disponível na página

Parâmetros
nome       |descrição                                   |tipo
-------|--------------------------------------------|----
section|Segmento que contém o elemento a ser clicado|WebDriver/WebElement
xpath  |Xpath do elemento a ser clicado             |string

#### WebDriverWaitFacade
~~~python
class WebDriverWaitFacade
~~~
Fachada para rotinas relacionados a objetos do tipo WebDriverWait do Selenium. Seus métodos são estáticos.

> métodos
* setup
~~~python
@staticmethod
def setup(driver, time)
~~~
Inicializa um instância da classe WebDriverWait

Parâmetros
nome       |descrição                                      |tipo
------|----------------------------------------------------|----
driver|WebDriver para acesso usando Firefox                |WebDriver
time  |Tempo limite de espera (em segundos) para a execução|string

Retorna
tipo         |descrição
-------------|---------
WebDriverWait|Para execução de um período de espera baseado em um regra

* wait_until_clickable
~~~python
@staticmethod
def wait_until_clickable(wait, xpath)
~~~
Para a execução até um determinado elemento esteja disponível para clicar ou estoure o tempo definido na instância de WebDriverWait

Parâmetros
nome       |descrição                                                        |tipo
-----|-----------------------------------------------------------------------|----
wait |WebDriverWait para execução de um período de espera baseado em um regra|WebDriverWait
xpath|Xpath do elemento a ser clicado                                        |string

* wait_until_visible
~~~python
@staticmethod
def wait_until_visible(wait, xpath)
~~~
Para a execução até um determinado elemento esteja visível ou estoure o tempo definido na instância de WebDriverWait

Parâmetros
nome       |descrição                                                        |tipo
-----|-----------------------------------------------------------------------|----
wait |WebDriverWait para execução de um período de espera baseado em um regra|WebDriverWait
xpath|Xpath do elemento a ser visualizado                                    |string

#### DriverFacade
~~~python
class DriverFacade
~~~
Fachada para rotinas relacionados a objetos do tipo WebDriver do Selenium. Seus métodos são estáticos.

> métodos

* switch_to_frame
~~~python
@staticmethod
def switch_to_frame(driver, xpath)
~~~
Modifica o foco de um WebDriver para um determinado frame

Parâmetros
nome       |descrição                      |tipo
------|------------------------------------|----
driver|WebDriver para acesso usando Firefox|WebDriver
xpath |Xpath do frame                      |string

* switch_to_parent
~~~python
@staticmethod
def switch_to_parent(driver)
~~~
Modifica o foco de um WebDriver para o frame "pai" do atual

Parâmetros
nome       |descrição                      |tipo
------|------------------------------------|----
driver|WebDriver para acesso usando Firefox|WebDriver

#### LocatingFacade
~~~python
class LocatingFacade
~~~
Fachada para rotinas que tem objetivo encontrar elementos de uma página web usando Selenium. Seus métodos são estáticos.

> métodos

* find_element
~~~python
@staticmethod
def find_element(section, xpath)
~~~
Encontra um determinado elemento na página ou em uma seção da página

Parâmetros
nome       |descrição                        |tipo
-------|-------------------------------------|----
section|Seção que contém o elemento procurado|WebDriver/WebElement
xpath  |Xpath do elemento procurado          |string

Retorna
tipo      |descrição
----------|---------
WebElement|O elemento procurado

* get_children
~~~python
@staticmethod
def get_children(section)
~~~
Encontra os elementos filhos de uma seção da página

Parâmetros
nome   |descrição                              |tipo
-------|---------------------------------------|----
section|Seção que contém o elementos procurados|WebDriver/WebElement

Retorna
tipo|descrição
----|---------
list|A lista dos elementos filhos

#### ExceptionsFacade
~~~python
class ExceptionsFacade
~~~
Fachada para o módulo selenium.common.exceptions do Selenium. Seus métodos são estáticos.

> métodos

* get_NoSuchElementException
~~~python
@staticmethod
def get_NoSuchElementException()
~~~
Retorna a exceção NoSuchElementException

Retorna
tipo |descrição
-----|---------
Class|NoSuchElementException

* get_TimeoutException
~~~python
@staticmethod
def get_TimeoutException()
~~~
Retorna a Exceção TimeoutException

Retorna
tipo |descrição
-----|---------
Class|TimeoutException

## utils
[source](https://github.com/PedroAntonioFS/Estudo-ML-e-Acoes/blob/dev/utils.py)
### classes
#### MarketDataMiner
~~~python
class MarketDataMiner
~~~
Template base para classes que coletam dados de páginas web

> métodos

* setup
~~~python
def setup(self)
~~~
Acessa uma página dado um url.

* mine
~~~python
def mine(self)
~~~
Coleta os dados de uma página web. Deve ser implementado pela classe herdeira.

* get_data
~~~python
def get_data(self, stock_type, ticker, from_date, to_date, interval)
~~~
Método central para a coleta de dados, deve ser implementado pela classe herdeira.

Parâmetros
nome   |descrição                                                    |tipo
---------|-------------------------------------------------------------|----
section  |Qual o tipo ou classe do ativo na bolsa. Ex: Ação, Bdr, FII* |string
ticker   |O Ticker do Ativo na Bovespa*                                |string
from_date|A data incial do período a ser considerado                   |string
to_date  |A data  final do período a ser considerado                   |string
interval |O intervalo entre os registros*                              |string

*OBS: Deve-se garantir que os valores passados formam um url válido no Website.

* close
~~~python
def close(self)
~~~
Finaliza a coleta.

#### StatusInvestScraper
Extende: [utils.MarketDataMiner](#MarketDataMiner)
~~~python
class StatusInvestScraper(MarketDataMiner)
~~~
Template baseado em MarketDataMiner para coleta de dados fundamentalistas no website Status Invest

> métodos

* setup
~~~python
def setup(self)
~~~
Acessa uma página da StatusInvest e realiza alguns passos inciais para viabilizar a extração: Fechar popups, anúncios etc.

* mine
~~~python
def mine(self)
~~~
Coleta os dados fundamentalistas de uma Ação ou Bdr.

Retorna
tipo|descrição
----|---------
dict|Os dados fudametalistas coletados. Ex.: D.Y, P/L, EV/EBITDA etc.

* convert
~~~python
def convert(self, data)
~~~
Converte os dados coletados do formato de dicionário para um DataFrame da biblioteca Pandas.

Parâmetros
nome|descrição                                                      |tipo
----|---------------------------------------------------------------|----
data|Os dados fudametalistas coletados. Ex. D.Y, P/L, EV/EBITDA etc.|dict

Retorna
tipo     |descrição
---------|---------
DataFrame|Os mesmos dados, mas formatados em uma tabela bidimensional

* get_data
~~~python
def get_data(self, stock_type, ticker, from_date, to_date, interval)
~~~
Método central para a coleta de dados. Aqui a URL é calculada e utilizada para acessar a página, os dados são coletados e convertidos.

Parâmetros: [Ver MarketDataMiner](#MarketDataMiner)

Retorna
tipo     |descrição
---------|---------
DataFrame|Os dados fudametalistas coletados. Ex. D.Y, P/L, EV/EBITDA etc.

#### YahooFinanceScraper
Extende: [utils.MarketDataMiner](#MarketDataMiner)
~~~python
class YahooFinanceScraper(MarketDataMiner)
~~~
Template baseado em MarketDataMiner para coleta de cotações históricas no website Yahoo Finance.

> métodos

* setup
~~~python
def setup(self)
~~~
Acessa uma página da Yahoo Finance e realiza alguns passos inciais para viabilizar a extração: Fechar popups, anúncios etc.

* mine
~~~python
def mine(self)
~~~
Coleta as cotações históricas de uma Ação ou Bdr. Os dados são baixados em um arquivo Excel.

* read_archive
~~~python
def read_archive(self, ticker)
~~~
Lê o arquivo Excel baixado com os dados das cotações.

Parâmetros
nome  |descrição                    |tipo
------|-----------------------------|----
ticker|O Ticker do Ativo na Bovespa|string

Retorna
tipo     |descrição
---------|---------
DataFrame|Os dados  coletados das cotações históricas

* delete_archive
~~~python
def delete_archive(self, ticker)
~~~
Apaga o arquivo Excel baixado com os dados das cotações.

Parâmetros
nome  |descrição                    |tipo
------|-----------------------------|----
ticker|O Ticker do Ativo na Bovespa|string

* get_data
~~~python
def get_data(self, stock_type, ticker, from_date, to_date, interval)
~~~
Método central para a coleta de dados. Aqui a URL é calculada e utilizada para acessar a página, o arquivo é lido e apagado.

Parâmetros: [Ver MarketDataMiner](#MarketDataMiner)

Retorna
tipo     |descrição
---------|---------
DataFrame|Os dados  coletados das cotações históricas

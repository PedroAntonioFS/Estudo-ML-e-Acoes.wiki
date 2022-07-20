# Glossário

> [Passos da Metodologia](#passos-da-metodolgia)

> 1. [Seleção](#seleção)

> [Outro Códigos](outros-codigos)

# Passos da Metodolgia
## Seleção
### Selection - Pt 1
A partir dos ativos fornecidos, um algoritmo foi aplicado para coletar dados fudamentalistas do website Status Invest.

Arquivos de entrada
nome                |descrição                                                          |
--------------------|-------------------------------------------------------------------|
Tickers_Bovespa.xlsx|Contém Tickers de Ações e Bdrs possívelmente disponíveis na Bovespa|


Arquivos de saída
nome                     |descrição                                                                                   |
-------------------------|--------------------------------------------------------------------------------------------|
dados_fudamentalistas.csv|Contém dados fundamentalistas de Ações e Bdrs dispoíveis na Bovespa                         |
dados_intermediarios.csv |Contém os mesmos dados de Tickers_Bovespa.xlsx, porém formatados em uma tabela bidimensional|

### Selection - Pt 2
A partir dos ativos fornecidos, um algoritmo foram aplicadas para coletar cotações históricas do website Yahoo Finance.

Arquivos de entrada
nome                     |descrição                                                                                               |
------------------------|---------------------------------------------------------------------------------------------------------|
dados_intermediarios.csv|Contém Tickers de Ações e Bdrs possívelmente disponíveis na Bovespa dispostos em uma tabela bidimensional|

Arquivos de saída
nome                   |descrição                                                       |
-----------------------|----------------------------------------------------------------|
cotacoes_historicas.csv|Contém cotações históricas de Ações e Bdrs dispoíveis na Bovespa|
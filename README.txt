1 - Análise Exploratória (EDA)
    - leitura devida (de acordo com o tipo) e armazenamento em dataframes, identificando com o número do ano contido no título de cada arquivo, todos os arquivos da pasta 'dados';
    - quantidade e posição das colunas de cada arquivo e exibição de seus respectivos cabeçalhos, tipos e dataframe de origem;

2 - Tratamento (Data Processing)
    - exclusão de todas as linhas cujos valores nas 13 últimas colunas correspondentes sejam NaN;
    - preenchimento dos campos NaN das duas primeiras colunas com o último campo (anterior) não vazio;
    - alteração da estrutura das 12 últimas colunas (mês/ano) para uma coluna 'Data' e uma coluna 'Preço';
    - união de todos os dataframes em um só;
    - criação de 'Mês' e 'Ano'a partir de 'Período';
    - alteração do tipo de dado de 'Preço' (os que não forem 'NaN')
        - converter para string,
        - remover o '.' separador de milhar,
        - substituir ',' separadora de decimais, por '.',
        - converter para float,
        - multiplicar por 100 para manter os centavos,
        - transformar para 'Int64';
    - geração e armazenamento de um arquivo .csv com os dados tratados e unidos;
    
3 - Análises propostas
    - Ranking de produtos por inflação dos preços (variação relativa mensal do preço do produto para o mesmo nível de comercialização);
    - Produtos sazonais ("Não informado" em várias datas e/ou inflação seguida de deflação nos preços);
    - U.F. com maiores variações ao longo do ano;
    - Ranking de diferença no preço do produto por nível de comercialização por U.F. no mesmo período (e possíveis causas);


utils
variação de preço = (preço mês - preço mês anterior) agrupado por produto, por nível de comercialização

inflação dos preços = (variação do preço)/(preço mês anterior)

inflação acumulada ano = somatório da inflação dos preços para todos os meses daquele mesmo ano

inflação acumulada últimos 12 meses


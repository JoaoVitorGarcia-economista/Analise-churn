Problema de negócio

A empresa enfrentava dificuldades em monitorar a perda de clientes de forma contínua e estruturada ao longo do tempo. Não existiam estatísticas claras que permitissem identificar clientes inativos, mensurar a taxa de rotatividade ou compreender em quais períodos a evasão de clientes se intensificava.

Sem esse tipo de análise, a empresa:

Reagia tardiamente à perda de clientes
Não identificava períodos críticos de evasão
Não conseguia priorizar ações de retenção

Diante desse cenário, surgiu a necessidade de criar uma análise estruturada de churn a partir do histórico de vendas.

Objetivo do projeto

O objetivo deste projeto foi desenvolver uma análise que permitisse:

Identificar clientes que deixaram de comprar
Definir e calcular a taxa de rotatividade
Acompanhar a evolução do churn ao longo do tempo
Gerar insights que apoiassem decisões estratégicas de retenção

Base de dados

Foi construída uma base de dados relacional utilizando SQLite, contendo registros de vendas simuladas.

Cada registro representa uma venda e possui:

Identificador do cliente
Data da compra
Valor da compra

A base contém centenas de clientes e registros de vendas distribuídos ao longo do tempo, permitindo análises temporais próximas a um cenário real de negócio.

Definição de churn (regra de negócio)

Para este projeto, definiu-se churn como:

Clientes que permaneceram mais de 90 dias sem realizar uma nova compra

Essa definição reflete um cenário comum em negócios baseados em recorrência ou recompra, nos quais longos períodos de inatividade indicam alto risco de evasão.

Metodologia e resolução

A análise foi realizada em Python, utilizando principalmente a biblioteca pandas, seguindo as etapas abaixo:

Carregamento e tratamento dos dados

Os dados foram extraídos de um banco SQLite e tratados para garantir o formato correto das variáveis, especialmente as datas de venda.

Identificação da última compra por cliente

Para cada cliente, foi identificada a data da compra mais recente, possibilitando o cálculo do tempo de inatividade em dias.

Classificação dos clientes (análise pontual)

Inicialmente, foi realizada uma análise de churn em um ponto fixo no tempo, utilizando como referência a última data disponível na base.

Com base na regra de 90 dias, os clientes foram classificados em:

Ativos
Churn

Essa análise forneceu uma visão geral do status da base ao final do período analisado.

Cálculo do churn ao longo do tempo (análise histórica)

Em seguida, a análise foi expandida para um formato histórico, recalculando mensalmente o status dos clientes.

Para cada mês analisado:

Considerou-se a última compra de cada cliente até aquele momento
Aplicou-se a regra de 90 dias sem compra
Calculou-se a taxa de rotatividade mensal

Essa abordagem permitiu observar a evolução do churn ao longo do tempo, identificando tendências e períodos críticos de evasão.

Visualização

Foi construído um gráfico de linha apresentando a evolução mensal da taxa de rotatividade, facilitando a interpretação dos resultados e a identificação de padrões.

Resultados e insights

A análise permitiu identificar:

Clientes com maior tempo sem compras, caracterizando alto risco de evasão
Variações relevantes na taxa de rotatividade ao longo do tempo
Períodos com aumento significativo do churn, indicando possíveis problemas de retenção ou efeitos sazonais

Esses resultados fornecem base objetiva para ações como:

Campanhas de reativação de clientes
Segmentação de clientes inativos
Ajustes em estratégias comerciais e de relacionamento

Conclusão

O projeto demonstrou como dados históricos de vendas podem ser utilizados para construir métricas relevantes de rotatividade e apoiar a tomada de decisão estratégica.

A integração entre SQL e Python permitiu transformar dados brutos em informações acionáveis, oferecendo uma visão clara sobre o comportamento dos clientes e os riscos de evasão ao longo do tempo.

Ferramentas utilizadas

Python
pandas
SQLite
SQL
Jupyter Notebook
matplotlib
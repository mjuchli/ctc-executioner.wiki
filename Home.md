# About

CTC-Executioner is a tool that provides an on-demand execution strategy for limit orders on crypto currency markets using Reinforcement Learning techniques. The underlying framework provides order book and match engine functionalities which allow to analyse order book data and derive features thereof. Those findings can then be used in order to dynamically update the decision making process of the execution strategy. Therefore, backtesting functionality is provided which allows to determine the performance of a model for a given historical data set. The project further conducts several experiments which analyse the behaviour of order matching in a controlled environment by utilising historical order book data with the aim to identify the limitations to overcome; as well as to provide insight of how to possibly exploit market situations for a more favourable execution to follow.

The methods being used are based on a research project (master thesis) currently proceeding at TU Delft.

# Motivation

Financial institutions make decisions on whether to buy or sell assets based on various reasons, including: customer requests, [fundamental analysis](https://www.investopedia.com/terms/f/fundamentalanalysis.asp), [technical analysis](https://www.investopedia.com/terms/t/technicalanalysis.asp), [top-down investing](https://www.investopedia.com/terms/t/topdowninvesting.asp), [bottom-up investing](https://www.investopedia.com/terms/b/bottomupinvesting.asp) and many more. The high-level trading strategies oftentimes define the purpose of their business and how the institution positions itself in the various financial markets and, if existent, towards its customers. Regardless of the high-level trading strategy that is being applied, the invariable outcome is the decision to buy or sell assets. Hence, an execution strategy aims to execute (buy or sell) orders of the demanded asset to a favourable price.

# Research objectives

The main objective of this research is to develop a machine learning based model of limit-order executions in an
order driven crypto currency market that can be utilised to optimize buying and selling of crypto currencies.
To achieve this, we firstly conduct several experiments to analyse the behaviour of previously proposed models in a controlled environment by utilising historical order book data with the aim to identify the limitation of these models. We then propose a reinforcement learning implementation and study the results with respect to the aforementioned limitations.
Questions to be answered include:
- How does trading time horizon and inventory affect execution?
- How does market liquidity provided by bid and ask orders affect execution?
- Is the performance of reinforcement learning limited to the findings of an empirical model that models the execution probability?

Another focus of this research is the aim to derive patterns from order book data.
Particularly, order book events are observed and an attempt is made to detect behavioural patterns of traders participating in the market.
Hence the objective is:
- Can patterns be detected within the vast amount of bid- and ask orders in crypto currency markets?

Lastly, we make an attempt to improve the execution strategy by incorporating the found patterns. 
Therefore the aim is to answer:
- Does pattern recognition of order book data allow to overcome the limitations of order execution proposed by statistical models and other machine learning approaches? 


***

[1] https://www.investopedia.com/terms/f/fundamentalanalysis.asp

[2] https://www.investopedia.com/terms/t/technicalanalysis.asp

[3] https://www.investopedia.com/terms/t/topdowninvesting.asp

[4] https://www.investopedia.com/terms/b/bottomupinvesting.asp

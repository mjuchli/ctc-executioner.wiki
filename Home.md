# About

CTC-Executioner is a tool that provides an on-demand execution strategy for limit orders on crypto currency markets using Reinforcement Learning techniques. 
The underlying framework provides functionalities which allow to analyse order book data and derive features thereof.
Those findings can then be used in order to dynamically update the decision making process of the execution strategy.

The methods being used are based on a research project (master thesis) currently proceeding at TU Delft.

# Research objectives

The main objective of this research is to develop a machine learning based model of limit-order executions in an
order driven crypto currency market that can be utilised to optimize buying and selling of crypto currencies.
To achieve this, we firstly conduct several experiments to analyse the behaviour of previously proposed models in a controlled environment by utilising historical order book data with the aim to identify the limitation of these models. We then propose a reinforcement learning implementation and study the results with respect to the aforementioned limitations.
Questions to be answered include:
- How does trading time horizon and inventory, as well as market liquidity, affect execution?
- Is the performance of reinforcement learning in the context of order execution limited to the findings of an empirical model for modelling the execution probability?

Another focus of this research is the aim to derive patterns from order book data.
Particularly, order book events are observed in order to imply certain behavioural patterns of traders participating in the market.
We then make an attempt to improve the execution strategy by incorporating found patterns. 

After all, we conclude our findings by answering:
- Is it possible to consistently trade shares for a price more favourable than the bid-ask mid price?
- Does pattern recognition of order book data allow to overcome the limitations of order execution proposed by statistical models and other machine learning approaches? 
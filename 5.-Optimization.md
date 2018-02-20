Given the expressed intention of buying and selling assets in a market where one has to place orders (see [Motivation](https://github.com/backender/ctc-executioner/wiki#motivation)), the fundamental question, as already stated by Kearns et. al. [5, 6], is as follows:
> "How should one buy (respectively sell) V shares of a given asset over a time horizon H while spending the least (respectively, receiving the most) of the counter asset (e.g. USD)."

Taking into consideration the previously mentioned [order types](https://github.com/backender/ctc-executioner/wiki/Order-book#order-types), a trader has a variety of options in order to fullfill his duties and buy (respectively sell) the demanded shares. 
In favour of simplicity three options are available [5]:
* “Submit a market order at time 0 for V shares.”
* “Submit a market order at time T for V shares.”
* “Submit a limit order at time 0 for V shares and a market order for the unexecuted shares (if any) at time T.”

To determine the most effective strategy is a non-trivial task; even though only two order types available. 
As limit orders can be placed arbitrarily deep in the order book, difficulties such as the risk of non-execution and unfavourable price movements have to be taken into consideration.

# Definitions

Many useful definitions which highlight the difficulties related to the order execution domain were stated by Lim et. al. [8].

## Impact cost

Moving the price up by executing large buy orders (respectively down for sell orders) at once. By splitting up a big order (e.g. V shares) into smaller pieces and spreading the execution over a time horizon H, the impact cost can be lessened.

## Opportunity cost

Arises when the price moves against our favour while splitting a big order into pieces and delaying execution. Therefore the opportunity to execute at a better price.

## Trade execution strategy

Optimizes trade-off between impact cost and opportunity cost and therefore trying to find best execution. 

# Behaviour

Kearns et. al. [5] determine which limit order price results in the most advantageous **execution price**. 
Furthermore, they introduce **risk** defined as the _standard deviation_ of those returns. 
Lastly, they combine the two techniques and derive the **efficient pricing frontier** (based on Markowitz efficient frontier [7]) which shows the trade-off between the risk and return. 

An attempt was made to demonstrate the behaviour of limit orders on Bitcoin order book from the past as well as artificially generated order books: https://github.com/backender/ctc-executioner/blob/master/notebooks/order_execution_behaviour.ipynb

# Evaluation

**Backtesting** is the process of executing a given strategy on historical data to determine what its performance would have been had it been used on a certain time t in past.
Price-only would not incorporate volume and limit orders (liquidity) available.
Limit orders allow for an educated guess whereby it is assumed that trades are filled by those and therefore ignores the time priority of all other limit orders at the same price level.
Another uncertainty during the backtest is whether the opposing entry which was chosen during the matching process would have actually remained in the book, as it would have been possible for the other trader to cancel his order shortly before the arrival of the to be placed order.

***

[5] Electronic Trading in Order-Driven Markets: Efficient Execution: https://www.cis.upenn.edu/~mkearns/papers/optexec.pdf

[6] Reinforcement Learning for Optimized Trade Execution: https://www.cis.upenn.edu/~mkearns/papers/rlexec.pdf

[7] Markowitz efficient frontier

[8] Optimal Trade Execution: An Evolutionary Approach: http://ieeexplore.ieee.org/document/1554806/

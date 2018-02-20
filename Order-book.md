# Properties

Figure 1: https://www.bitfinex.com/t/BTC:USD

The order book consists of _limit orders_ placed on either _bid_ (representing potential buyers) or _ask_ (representing potential sellers) side of the book.
The two sides are separated by the _spread_. 
For example, Figure 1 illustrates the state of the order book “BTC/USD” at some time _t_. 
The current best bid-price, on the buyer side (left), is $14,910.00 and the best ask-price, on the seller side (right), is $14,930.00.
Therefore, the spread is currently $20.00 wide. 
> Note that the exchanges, in this case Bitfinex, define a minimal spread per asset as well as a minimum quantity to be traded). 

In order to appear in either of the side of the order book, a trader is required to place an Order of type _limit_. 
To the accumulation of unexecuted trades at the same price level in the same order book state, we refer to as _order book entry_.
The order book entry resides on a certain _level_ in either side of the book.
Furthermore, to the state of the order book at time t we refer as the _order book state_. 
Moreover, for every executed order (e.g. trade), the order book state changes and a new state evolves.
The same applies for new or amended limit orders.
After all, the order book could simply be regarded as an ordered list of order book states.

# Order Types

If the limit price in a buy order is higher (respectively lower for a sell order), the matching engine of the exchange matches this order with an order of the opposing side (e.g. seller side in case of a buy order or buyer side in case of a sell order) and executes a trade for both parties. The disadvantage of this order type is the uncertainty of whether the order gets executed in the first place. In case no trade from the opposing side appears, the order remains (possibly forever) unexecuted.

In addition to the limit order, the market order allows the trader to express his desire to buy (respectively sell) for the best available price. Therefore the matching engine executes trades starting from the price of the opposing side that is closest to the spread, then traverses down the book. Hence, market orders tend to become expensive, especially for large orders.

# Implementation

- [ ] [#1](https://github.com/backender/ctc-executioner/issues/1): A more stable and efficient implementation ([PyLimitBook](https://github.com/danielktaylor/PyLimitBook)) should be used.

# Match-Engine
The objective of the match engine is to match buyers with sellers. It uses price-time priority: price matters more than arrival order, and when two orders have the same price, the one that arrived first fills first.

## v1 Scope
- **In scope:** limit orders (buy and sell), cancels by order ID, a single instrument, in-memory and single-threaded, with price-time priority matching, partial fills and trade reporting.
- **Next (v2):** market orders, order modifies, multiple instruments
- **Out of Scope:** networking, persistence, multithreading

## Matching rules (price-time priority)
- Orders match when an incoming order **crosses the book**: a buy whose limit is > the best ask, or a sell whose limit price is < the best bid.
- **Price priority:** the best price fills first, meaning the highest bid or the lowest ask.
- **Time priority:** among resting orders at the same price, the earliest arrival fills first (FIFO).
- **Execution price:** trades execute at the **resting order's price**, not the incoming order's.
- **Partial fills:** an incoming order can match against several resting orders. Any unfilled remainder rests on the book at its limit price.

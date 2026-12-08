# Match-Engine
The objective of the match engine is to match buyers with sellers. It uses price-time priority: price matters more than arrival order, and when two orders have the same price, the one that arrived first fills first.

## v1 Scope
    **In scope:** limit orders (buy and sell), cancels by order ID, a single instrument, in-memory and single-threaded, with price-time priority matching, partial fills and trade reporting.
    **Next (v2):** market orders, order modifies, multiple instruments
    **Out of Scope:** networking, persistence, multithreading

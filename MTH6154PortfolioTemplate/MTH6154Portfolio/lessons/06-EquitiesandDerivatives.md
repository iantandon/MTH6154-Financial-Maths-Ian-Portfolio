# 6. Equities and Derivatives
[Back to contents](../README.md)

## Summary
This lesson covers concepts of shares and their derivatives. We look at different types of derivatives, focusing on forwards and options, and take a look at their characteristics and valuation methods.

# 6.1 What are equities and derivatives?

Equities are assets that represent ownership of a certain entity or company. Owning an equity in return may give you returns from the equity value rising, i.e., capital gains, or a company may choose to pay out a dividend, which is essentially when a firm pays a certain amount per share to each shareholder. This could be due to excellent performance or a sell-off of a part of the company itself, etc.

Derivatives is a contract which is valued up on the underlying asset. This underlying asset can be anything: a bond, a share, alternative assets, etc.

Derivatives can be used for three functions:

-  Speculation
-  Arbitrage
-  Hedging

To understand derivatives at a basic level, let's assume that derivatives have no associated costs such as transaction costs and that owners and buyers of derivatives or any asset can borrow at the risk-free rate. Let's also say we can short and long derivatives, where short is selling the contract and long is purchasing the contract, and that there aren't any associated benefits or costs with the derivatives such as dividends, storage costs, etc.

# 6.2 Forward Contracts

A forward contract is an agreement between two parties. The agreement involves one party agreeing to purchase or sell an asset at a future date at a certain agreed price. This price is agreed at the start of the contract.

The payoff of a forward depends on which side you take of the forward contract:

If long:

$$\text{Long forward payoff} = S(T) - F$$

If short:

$$\text{Short forward payoff} = F - S(T)$$

where:

-  $S(T)$ is the price of the underlying asset at maturity
-  $F$ is the forward price, which is the purchase price for the long party of the contract
-  $T$ is the maturity date of the contract

Due to the no-arbitrage principle, the purchase price, also known as the forward price, $F$, can be calculated by:

$$F = S(0)\,e^{rT}$$

# 6.3 Options and Option Characteristics

An option is a contract that gives a party the right to buy or sell the underlying at an agreed price, known as the strike price K, at maturity T. There are many variants of options, for example, European and American options. European options can only be exercised at maturity, and American options can be exercised at any time between the initiation and expiration of the contract. Options have two types: call and put.

Call Options:

- A right to buy the underlying asset at the exercise price.

Put option:

- A right to sell the underlying asset at the exercise price.

The payoff of an option is the value of the derivative contract. For example, if you buy a call option, then you have the right to buy the asset at a certain price. You would only want to buy that asset if the market price of the asset is higher than the purchase price otherwise, you can just buy the asset from the market instead.

The option payoff is only exercised when:

Call: The option is exercised when $S(T) > K$:
-  $$\text{Call payoff} = \max\big(S(T) - K,\, 0\big)$$

Put: The option is exercised when $S(T) < K$:
-  $$\text{Put payoff} = \max\big(K - S(T),\, 0\big)$$





## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.

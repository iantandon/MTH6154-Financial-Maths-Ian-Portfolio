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

# 6.4 Put-Call Parity

The put-call parity is a concept that follows the no-arbitrage principle, where we can find the relationship between call and put option prices. The relationship is as follows:

$$S(0) + P = C + K\,D(T)$$

where:

- $S(0)$ = Current share price.
- $P$ = Price of the European put option.
- $C$ = Price of the European call option.
- $K$ = Strike price.
- $D(T)$ = Discount factor

This relationship assumes that the underlying assets don't have associated benefits or costs such as dividends or storage costs and that they both have the same exercise price $K$.

The main concept is that, regardless of price changes, the value of the two portfolios on each side will be equal in price to be compliant with the no-arbitrage principle.

## My example

An investor owns shares in a supermarket. They are worried the share price might fall over the next year and want to protect his investment.

Each share is worth £80 today and pays no dividends. The one-year discount factor is $D(1) = 0.95$. A European call option with a strike price of £80 and one year to expiry costs £7.20.

1) Calculate the fair one-year forward price.
2) Use put–call parity to find the price of a European put with the same strike and expiry.
3) Show the value at expiry of:
   Portfolio A: one share and a short forward contract
   Portfolio B: one share and one European put
4) After allowing for the cost of the put, for what share prices is Portfolio B better than Portfolio A?

Q1)

$$F = \frac{S(0)}{D(T)} = \frac{80}{0.95} \approx \textbf{£84.21}$$

A short forward lets the investor fix a selling price of £84.21 in one year.

Q2)

$$P = C + K\,D(T) - S(0) = 7.20 + 80(0.95) - 80 = \textbf{£3.20}$$

Q3)

$$V_A(T) = S(T) + (F - S(T)) = 84.21$$
$$V_B(T) = S(T) + (80 - S(T))^+ = \max(S(T), 80)$$
| $S(T)$ | 60 | 70 | 80 | 90 | 100 |
|---|---|---|---|---|---|
| A | 84.21 | 84.21 | 84.21 | 84.21 | 84.21 |
| B | 80 | 80 | 80 | 90 | 100 |

Q4)

The put costs £3.20 today, which is worth $3.20 / 0.95 \approx £3.37$ at expiry. Portfolio B is better when

$$S(T) - 3.37 > 84.21 \quad\Longrightarrow\quad S(T) > \textbf{£87.58}$$

## Solved exercises

### Exercise 6.3 (from Exercise Sheet 6)

Write down an expression of put-call parity if interest is continuously compounded.

$$C - P = S_0 - Ke^{-rT}$$

### Exercise 6.4 (from Exercise Sheet 6)

A stock trades at £12. European call and put options with $T = 10$ and $K = 30$ cost £12.5 and £14.5. Use put-call parity to find the interest rate.

$$12.5 - 14.5 = 12 - 30e^{-10r}$$

$$30e^{-10r} = 14$$

$$r = \frac{1}{10}\ln\frac{30}{14} = 7.62\%$$

## Spreadsheet

[06-EquitiesandDerivatives.xlsx](../Spreadsheets/06-EquitiesandDerivatives.xlsx): This file prices a forward and uses put-call parity to get the put price. It also tabulates payoffs at maturity for forwards, calls and puts. On Forwards & PCP, change B7:B11 and look at the forward price in B16, the put price in B20 and the parity check in B23. On Payoffs, change B7:B8 and look at the payoff table from row 13.

# 4. Bonds

[Back to contents](../README.md)

## Summary
In this chapter, we look at how we can value simple bonds. We look at the interest rate, maturity, and term structure of interest rates.

## 4.1 Bonds Characteristics

A bond is a financial instrument categorised as a fixed income instrument where investors lend to borrowers. Bond issuers are commonly firms and the government. Essentially, an investor will buy a bond (lend to firms or governments) and the bond issuers (the firms or governmennts) in return will pay the bond investors back with some interest and the original principal amount. The interest is the extra fee which the bond issuers pay due to the investor lending the capital in the first place. The principal amount and interest can be payed in different structures. For example, a firm may pay some principal and interest on an annual basis for x years or a firm may pay the investor at the end of maturity of the bond. There are many other payment structures for bonds.

There is some terminology for fixed income securities:

- Issue price: the price at which an investor pays to buy the bond
- Face Value($P$): The value which is needs to be paid back to the investor
- Maturity($T$): The length of which the bond lasts. When the bond reaches maturity the bond issuer would have paid the investor back
- Coupon payment($C$) intervals or frequency: How often the bond issuer will pay parts of the face value to the investor
- Coupon rate ($c$): The annual percentage which the bond issuer will pay back the investor
- Redemption Value (Redemption factor = $R$): The amount which the investor gets back when the bond matures
- Zero-Coupon Bond (ZCB): a type of bond where there are no coupon payments made. The bond holder only receives one final payment at maturity

We can calculate the coupon payment value by doing:

$$C = \frac{P\,c}{m}$$

To understand bond value calculations redemption factor ($R$) is an important variable. To value how much a bond issuer must pay the investor we use:

$$RP$$

When:

- $R$ = 1, the bond redemption value is = par which is also known as the face value
- $R$ < 1, the bond redemption value is below par, also known as a discount, which means the investor receives less than par
- $R$ > 1, the bond redemption value is above par, known as a premium, which means the investor receives more than par

This is an important variable for bond valuation

## 4.2 Present Value of a bond

The present value of a bond is the sum of the discounted coupon payments and the face value of the bond it can be represented by the equation (when rates are expected to be the same):
  
$$PV = \sum_{i=1}^{T} \frac{C}{(1+r)^i} + \frac{RP}{(1+r)^T}$$

This formula assumes annual coupon payments.

In markets, interest rates are ever-changing; hence, we use this equation:

$$PV = \sum_{i=1}^{n} C_i\, D(T_i) + RPD(T_n)$$

- $C_i$ = Coupon payment at time $T_i$.
- $D(T_i)$ = Discount factor for time $T_i$.
- $P$ = Face value of the bond.
- $R$ = Redemption factor.
- $T_n$ = Maturity of the bond.
- $n$ = Total number of coupon payments.

## 4.3 No arbitrage principle and the law of one price

Arbitrage is defined as a risk-free profit. Essentially means your investments takes no exposures in any risk in the market and you still are able to make a profit. Arbitrage opportunities, however, do not exist, as if there is an arbitrage opportunity, the stakeholders in the market will exploit the opportunity, meaning the market prices would stabilise itself hence remove the arbitrage opportunity from the market.

If an arbitrage opportunity exists, it must meet the following three conditions:

- The net initial investment $P(0)$ = 0
- The future value has to be negative, $P(T)\geq0$
- There must be a positive probability of making a profit, $P(T)>0$
  
The no-arbitrage assumption also assumes that trading in markets has no external costs, such as transaction costs and taxation.

The law of one price states that two different assets with the same future cash flows must have equal prices today ($P_x = P_y$)




## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.

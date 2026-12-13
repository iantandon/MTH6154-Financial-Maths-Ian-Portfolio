# 4. Bonds

[Back to contents](../README.md)

## Summary
In this chapter, we look at how we can value simple bonds. We look at the interest rate, maturity, and term structure of interest rates.

## 4.1 Bonds Characteristics

A bond is a financial instrument categorised as a fixed income instrument where investors lend to borrowers. Bond issuers are commonly firms and the government. Essentially, an investor will buy a bond (lend to firms or governments), and the bond issuers (the firms or governments) in return will pay the bond investors back with some interest and the original principal amount. The interest is the extra fee that the bond issuers pay due to the investor lending the capital in the first place. The principal amount and interest can be paid in different structures. For example, a firm may pay some principal and interest on an annual basis for x years or a firm may pay the investor at the end of maturity of the bond. There are many other payment structures for bonds.

There is some terminology for fixed income securities:

- Issue price: the price at which an investor pays to buy the bond
- Face Value($P$): The value that needs to be paid back to the investor
- Maturity($T$): The length of time the bond lasts. When the bond reaches maturity, the bond issuer would have paid the investor back
- Coupon payment($C$) intervals or frequency: How often the bond issuer will pay parts of the face value to the investor
- Coupon rate ($c$): The annual percentage that the bond issuer will pay back to the investor
- Redemption Value (Redemption factor = $R$): The amount which the investor gets back when the bond matures
- Zero-Coupon Bond (ZCB): a type of bond where there are no coupon payments made. The bondholder only receives one final payment at maturity

We can calculate the coupon payment value by doing:

$$C = \frac{P\,c}{m}$$

To understand bond value calculations, the redemption factor ($R$) is an important variable. To value how much a bond issuer must pay the investor, we use:

$$RP$$

When:

- $R$ = 1, the bond redemption value is = par which is also known as the face value
- $R$ < 1, the bond redemption value is below par, also known as a discount, which means the investor receives less than par
- $R$ > 1, the bond redemption value is above par, known as a premium, which means the investor receives more than par

This is an important variable for bond valuation

## 4.2 Present Value of a bond

The present value of a bond is the sum of the discounted coupon payments and the face value of the bond; it can be represented by the equation (when rates are expected to be the same):
  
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
- The future value has to be non-negative, $P(T)\geq0$
- There must be a positive probability of making a profit, $P(T)>0$
  
The no-arbitrage assumption also assumes that trading in markets has no external costs, such as transaction costs and taxation.

The law of one price states that two different assets with the same future cash flows must have equal prices today ($P_x = P_y$) due to the principle of no arbitrage

Replicating assets is a method to create imitations of other assets. For example, if there is a 5-year annual bond that pays annually, you can replicate this by having a bond of 2 years and then buying a bond of 3 years which has the same coupon. There is another method called put-call parity, which is a replication method used for equity derivatives.

Essentially, whatever asset you are replicating, the replicated portfolio must have the same cash flows and, in the end, must have the same profitable opportunity as the original asset you are replicating.

## 4.4 Bond Yields

A bond yield (Yield to maturity (YTM)) is the interest rate that the investor essentially earns for purchasing that bond. You can find the YTM by trying to find the interest rate that equates the present value of the bond to the purchase price. This assumes that the bond coupon payments are reinvested at the same rate (yield).

$$P_0 = \sum_{i=1}^{n} \frac{C_i}{(1+r)^{T_i}} + \frac{RP}{(1+r)^{T_n}}$$

We can roughly understand if a bond is trading at a premium, discount, or at par. This can be done by comparing the bond price to the face value of the bond. If the price is greater than face value, that indicates the bond is trading at a premium and that the interest rate is lower than the coupon rate. The inverse happens when the bond price is lower than the bond's face value.

## 4.5 Term structure of interest rates (Spot rates and forward rates)

Markets on average give the interest rate for 1 year. However, if you want to invest for longer time periods, the interest rate is slightly different. These rates are called the spot rates, which are the rate you would receive per year for the length of the period you make an investment for.

We can work out the spot rate by using simple interest rates:

$$s_T = (1 + r_T\,T)^{1/T} - 1$$

-  $s_T$ = Spot rate for maturity $T$.
-  $r_T$ = Simple interest rate for maturity $T$.
-  $T$ = Time to maturity.

## 4.6 Forward Rates

A forward rate is an agreement made by an investor to either borrow or lend at a specific rate, decided at time = 0, in the future. A spot rate is the rate that an investor can receive today for any maturity. A forward rate is the rate which an investor can receive for a certain maturity after a certain number of years. Spot rates can be used to determine the forward rate, and forward rates can be used to determine the spot rate by the equation:

$$f_{n_1,n_2} = \left(\frac{(1+s_{n_2})^{n_2}}{(1+s_{n_1})^{n_1}}\right)^{\frac{1}{n_2 - n_1}} - 1$$

## My example
An investor sees a two-year bond for sale at £5,400. It has a face value of £5,000, pays a 6% coupon at the end of each year, and repays 101% of the face value at the end ($R = 1.01$).

The spot rates are $s_1 = 3\%$ and $s_2 = 4\%$. Assume everyone can borrow and lend at these rates and can short-sell bonds.

1) Write down the bond's cash flows and find its fair price.
2) Is there an arbitrage opportunity? If so, how could someone make a risk-free profit?
3) Without finding the exact yield, show that it is below both spot rates. What does this tell the investor about the price?
4) Find the forward rate $f_{1,2}$ and explain what it means.

Q1)

$$C = 5000 \times 0.06 = 300, \qquad RP = 1.01 \times 5000 = 5050$$

| Time (years) | Cash flow (£) |
|---|---|
| 0 | -5,400 |
| 1 | +300 |
| 2 | +5,350 |

$$PV = \frac{300}{1.03} + \frac{5350}{(1.04)^2} = 291.26 + 4946.38 = 5237.64$$

Q2)

The bond sells for £5,400 but is only worth £5,237.64, so it is overpriced. Someone could:

1. Short-sell the bond and receive £5,400.
2. Put £291.26 in a one-year deposit, which grows to £300.
3. Put £4,946.38 in a two-year deposit, which grows to £5,350.

| Year | Short bond (£) | Deposits (£) | Net (£) |
|---|---|---|---|
| 0 | +5,400 | -5,237.64 | +162.36 |
| 1 | -300 | +300 | 0 |
| 2 | -5,350 | +5,350 | 0 |

The deposits cover everything owed on the bond, leaving a risk-free profit of £162.36 today.

Q3)

At the lowest spot rate of 3%:

$$PV(0.03) = \frac{300}{1.03} + \frac{5350}{(1.03)^2} = 291.26 + 5042.89 = £5{,}334.15$$

This is below the £5,400 price. A lower rate would be needed to push the PV up to £5,400, so

$$r < 3\% < 4\%$$

If the investor buys the bond they would earn less than market rate so they should buy it at £5,400

Q4)

$$f_{1,2} = \frac{(1.04)^2}{1.03} - 1 = 0.050097 \approx \textbf{5.01\%}$$

This is the rate that can be agreed today for lending or borrowing from year 1 to year 2. Investing at 3% for one year and then at 5.01% for the next year gives the same result as investing at 4% a year for two years.

## Solved exercises

### Exercise 4.1 (from Exercise Sheet 4)

Write down the cash-flow stream generated by a 3-year bond, with face value £200,000, semi-annual coupons at rate 6% per annum, and redeemable at par.

$$\text{Coupon} = \frac{0.06}{2} \times 200000 = 6000$$

| $t$ | 0.5 | 1 | 1.5 | 2 | 2.5 | 3 |
|---|---|---|---|---|---|---|
| Cash flow (£) | 6,000 | 6,000 | 6,000 | 6,000 | 6,000 | 206,000 |

### Exercise 4.6 (from Exercise Sheet 4)

Suppose that the no-arbitrage price of 1,000 zero-coupon bonds each with maturity 1 year is £931 and that the no-arbitrage price of 1,000 zero-coupon bonds each with maturity 3 years is £785. Calculate (a) the spot rates $s_1$ and $s_3$; (b) the 2-year forward rate $f_{1,3}$.

$$V_1 = 0.931, \qquad V_3 = 0.785$$

$$(a)\quad s_1 = \frac{1}{0.931} - 1 = 7.41\%, \qquad s_3 = \left(\frac{1}{0.785}\right)^{1/3} - 1 = 8.40\%$$

$$(b)\quad (1+f_{1,3})^2 = \frac{0.931}{0.785} \implies f_{1,3} = 8.90\%$$

## Spreadsheet

[04-Bonds.xlsx](../Spreadsheets/04-Bonds.xlsx): This workbook prices bonds: Bond Pricing values a coupon bond, finds its yield to maturity, and says whether it's worth buying at the market price, and Term Structure gets spot rates from zero-coupon bond prices and then the forward rate between any two years. On Bond Pricing, change the inputs in B7:B12 and check the fair price, yield, and results in B19:B24. On Term Structure, change the prices in B12:B16 and the start and end years in B21:B22, then look at the spot rates in D12:D16, the forward rate in B25, and the curve shape in B30:B31.

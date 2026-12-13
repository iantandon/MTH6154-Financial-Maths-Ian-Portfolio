# 1. Interest rates

[Back to contents](../README.md)

## Summary
## Simple Vs Compound Interest

Simple interest is the interest that is added to the original principal amount for holding an investment for a period.
The interest amount is dependent on the amount of principal originally deposited or invested.

Simple interest works like this: 
$$A = P\left(1+\frac{r}{n}\right)^{n}$$
                  

Compound interest is interest that is earned on both the original principal plus interest from previous compounding.
The balance of the combined principal and interest is used to calculate the new value of the balance, which includes the interest from "compounding".

Compound Interest works like this:
$$A = P(1 + r/n)^{nt}$$


## Nominal Vs Effective Rates

Interest is earned or paid on principal and interest that has been previously accumulated from past compounding. This means that the amount of interest after
every time the capital is compounded affects how much money is effectively in your account by the end of the maturity of that investment. This means that
the nominal interest rate is not an accurate measurement of return. To compute an accurate statistic to understand the real return, we use the effective rate, 
which is a measure of the actual growth of capital while taking compounding into account.

$$
r_{\text{eff}} = \frac{P(1+r/n)^n-P}{P} =\left(1+\frac{r}{n}\right)^{n} - 1
$$


## Continuous Compounding

Compounding can occur at different frequencies. For example, it can be annually, semi-annually, quarterly, monthly, and so on. If the frequency is infinite, 
then we call it continuous compounding. This is where $n \to \infty$.

$$ \lim_{n\to\infty} P\left(1+\frac{r}{n}\right)^n = Pe^r $$

The effective rate when using continously compounded interest is $r_{\text{eff}} = \frac{Pe^r-P}{P} = e^r-1$. If an investment is compounded n times a year, then $P(1 + r/n) ^ {nT} = Pe^{rT}$. 
We can also rearrange the formula to calculate the time for an investment to double in value, which can be simplified to $T = In(2) / r$.

## Variable Interest Rates

Interest rates can change over time as markets change. Therefore, we may not be able to use a "constant" interest rate. Instead, we can represent them as a function of time $r(t)$.
This is known as the instantaneous rate at time t (assuming continuous compounding).
We can derive the rate at which an investment could grow by using its current value $(P(0))$ and the instantaneous interest rate $r(t)$. We can see that there is an expression using a differential equation.

$$P'(t)=P(t0)r(t)$$

We can calculate the future value of an investment as interest rates change over time, and the interest is also being continuously compounded, by:

$$P(t)=P(0)e^{\int_0^t r(u)du}$$

This equation shows what the value of an investment is after a period. $P(0)$ is the initial amount that is deposited. The integral part of this equation is a representation of the accumulated interest in a certain time period $t$.

The yield curve can be represented by the function: $\bar{r}(t)=\frac{1}{t}\int_0^t r(u)\,du$

The yield curve can be used to calculate an average interest rate, which represents the rate for the investment period. This is useful in the case of variable interest rates. 
Once we have $\bar{r}(t)$ we can use this rate to determine the value of $(P(t))$ by doing:

$$P(t)=P(0)e^{\bar{r}(t)t}$$

We can also calculate the effective interest rate, which takes into account multiple compounding periods by:

$$r_{eff}(T)=e^{\bar{r}(T)}-1$$

## Inflation

Inflation is an increase in the general price level. This can be represented as a percentage calculated by taking the percentage change in the price level between the year t and year t-1.
Inflation can be represented in annualised form by $r_{inf}$. This represents how much you accumulated capital must grow for the capital to have the same purchasing power after a year.

To see the performance of an investment, we have to factor in inflation to see the real growth. The real growth $r_{a} is the real interest rate or the inflation-adjusted interest rate. We can calculate the real interest rate by

$$r_a = \frac{r - r_{inf}}{1 + r_{inf}}$$

When we have compounding effects throughout the year we use the effective rate instead of the nominal rate to determine inflation adjusted returns by:

$$r_a = \frac{r_{eff} - r_{inf}}{1 + r_{inf}}$$.

When inflation rates are low we can approximate real returns by :

$$r_a\approx r_{eff}-r_{inf}$$


## My example
Investment Returns

Let's say I deposit £1000 into a savings account at XYZ Bank, which currently offers a nominal interest rate of 4% compounded monthly.
If I leave the money in this savings account for 2 years, then:
1) What will be the end balance in my account after the 2 years?
2) What is the effective annual interest rate?
3) What is the inflation-adjusted effective interest rate if inflation is 3.6%?

Q1) We need to find the accumulated value in the account, which is represented by:
   
$$A = P(1 + r/n)^{nt}$$

- $P$ = 1000
- $r$ = .04
- $n$ = 12
- $T$ = 2

$$A = 1000(1+.04/12)^{12 x 2}$$

$$A = £1083.14$$

Q2) To find the effective annual interest rate we use:

$$r_{\text{eff}} = \frac{P(1+r/n)^n-P}{P} =\left(1+\frac{r}{n}\right)^{n} - 1$$

- $r$ = .04
- $n$ = 12

$$r_{\text{eff}} = (1+\frac{.04}{12})^{12} - 1$$

$$r_{\text{eff}} = 4.074 $$

Q3) To find the inflation-adjusted effective interest rate :

$$r_a = \frac{r_{eff} - r_{inf}}{1 + r_{inf}} - 1$$

- $r_{\text{eff}}$ = .04074
- $r_{inf}$ = .04

$$r_a = \frac{.04074 - .04}{1 + .04} - 1$$

$$r_a = 0.458% $$

## Solved exercises

### Exercise 1.6 (from Exercise Sheet 1)
Credit card company A charges a 23.4% nominal rate compounded daily, credit card company B charges a 23.5% nominal rate compounded monthly, and credit card company C charges a 24.2% nominal rate compounded annually. Which company offers the best deal?

$$r_{\text{eff}} = \left(1+\frac{r}{n}\right)^n - 1$$

| Company | Effective rate |
|---|---|
| A | $(1+0.234/365)^{365}-1 = 26.35\%$ |
| B | $(1+0.235/12)^{12}-1 = 26.20\%$ |
| C | $24.20\%$ |

**Answer: C** (lowest effective rate).

### Exercise 1.8 (from Exercise Sheet 1)

Consider a deposit of \$1 that accrues a nominal interest rate of 100% compounded $n$ times a year. Calculate how much money you will have in the bank in one year as $n$ tends to infinity.

$$\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n = e \approx 2.718$$

**Answer: \$2.72**

## Spreadsheet

[01-InterestRates.xlsx](../Spreadsheets/01-InterestRates.xlsx): 
This workbook compares three savings accounts for a house deposit, each with a different compounding frequency, and shows each one's effective rate, final balance, interest earned and inflation-adjusted real rate to find the best one. A second tab charts how a deposit grows over time under simple, annual, quarterly, monthly and continuous interest, showing that more frequent compounding helps but levels off at the continuous limit. Inputs that need to be changed are highlighted in yellow.

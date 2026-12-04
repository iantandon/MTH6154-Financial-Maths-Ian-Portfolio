# 2. Present Value

[Back to contents](../README.md)

## Summary
Present Value discounts expected future cash flows so we can measure their value in today's market.
This allows us to compare cash flows that occur at different time periods to identify possible investment opportunities.

## 2.1 Present Value
The value of capital is worth more than it is in the future due to inflation, as we discussed in the previous chapter.
If we make an investment in which we are told that it will pay cash every x period, then we can see what the investment 
is actually worth today, as we haven't received the payments until the payment dates of the investment.
To find out how much that payment is worth today, we can use the present value equation:

$$PV= \frac{FV}{\left(1+\frac{r}{n}\right)^{nt}}$$

If the payments received are not fixed, meaning that after period 1 we receive x cash, at period 2 we receive y, etc
then we can derive this equation to work out the value of an investment using this equation, where $a_i$ represents the different values of the cash flows at period $i$.

$$ PV=\sum_{i=1}^{n}\frac{a_i}{(1+r)^i} $$

The divisors of the equations above are also known as the discount factor. The discount factor is a representation of how much our cash flows should be discounted 
by and includes the different risk premiums to form a rate $r$, which is the discounting factor rate.

There are different equations for different discount factor rates $D(T)$ according to the type of compounding and frequency of compounding:
Annual Compounding: interest is compounded once a year

$$D(T)=\frac{1}{(1+r)^rt}$$

Compounding occuring at multiple periods:

$$D(T)= \frac{1}{\left(1+\frac{r}{n}\right)^{nt}}$$

Continuously compounded:

$$D(T)=\frac{1}{(e)^rt}$$

Continuously compounded with variable interest rates:

$$D(T)=\frac{1}{(e)^{\bar{r}(T)t}}$$

## 2.2 Net Present Value (NPV)

Net present value is a measure used to determine whether an investment is really worthwhile.
For example, if you invest in an asset that pays fixed cash flows $C_k$, the asset must first be purchased, which means there is an initial cost $C_0$.
The net present value uses the present value of the asset's future cash flows and the investor's initial investment to determine whether the asset is worth purchasing.

$$NPV=\sum_{k=1}^{n}\frac{C_k}{(1+r)^{t_k}}-C_0$$

In this case, $r$ is known as the investor's required rate of return. This rate is essentially what an investor expects their return to be if they invest in the asset.


  







## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.

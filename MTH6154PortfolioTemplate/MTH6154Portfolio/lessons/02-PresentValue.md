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
If the NPV is negative, then this means that if the investor buys the asset and then receives the payments from it, it will not be worth the initial investment.

## 2.3 Internal Rate of Return

The internal rate of return is the rate at which the net present value is equal to 0. This means that if an investor buys an asset, what rate of return do they really expect to achieve?

$$0=\sum_{k=1}^{n}\frac{C_k}{(1+IRR)^{t_k}}-C_0$$

## 2.4 Perpetuities

A perpetuity is where the payments which are made at regular intervals continue indefinitely. Previously in the notes we looked at assets with maturities however perpetuities do not have a maturity.
We can work out the present value of these infinite number of payments by doing:

$$PV = C/r$$

## My example
A businessman has a car manufacturing factory and needs to replace its machines as they are outdated.
The businessman receives a quote of £12,000 from a company who sells machines which the businessman needs.

The businessman expects to earn £7,000 in year 1 and £5,500 in year 2.
At the end of year, the businessman disposes of the machines as they become out of date for £2500: 

| Time (Years) | Cash Flow (£) |
| :---: | ---: |
| 0 | -12,000 |
| 1 | +7000 |
| 2 | +5,500 + 2500|

Assuming the effective market interest rate is 4%:

1) Calculate the present value (PV) of the future cash flows and the net present value (NPV).
2) Calculate the internal rate of return (IRR).
3) Decide whether the investment is worthwhile.

Q1) To work out PV and NPV:

$$ PV=\sum_{i=1}^{n}\frac{a_i}{(1+r)^i} $$

- $a_i$ = 7000, 8000
- $r$ = .04
- $n$ = 2
- $T$ = 1,2

$$PV=\frac{7000}{1.04}+\frac{8000}{(1.04)^2}$$

$$PV = £14,127.22$$

$$NPV=PV-P=£14,127.22-£12,000=£2127.22$$

Q2) To calculate the IRR:

$$£12,000=\frac{7000}{1+IRR}+\frac{8000}{(1+IRR)^2}$$

Rearranging and simplifying the equation leads us to:

$$12IRR^2+17IRR-3=0$$

If we solve this quadratic:

$$r=\frac{-17\pm\sqrt{17^2-4(12)(-3)}}{2(12)}$$

$$r=\frac{-17\pm\sqrt{433}}{24}$$

This gives us two solutions:

$$r\approx0.15869 \quad \text{or} \quad r\approx-1.57536$$

We can not use the negative rate; therefore, the $IRR$ is around 15.87%.

Q3) The net present value is positive, and the Internal rate of return is greater than the effective market interest rate therefore, the investment will be worthwhile.

## Solved exercises

### Exercise 2.3 (from Exercise Sheet 2)

You buy a car with a loan of £12,000, to be repaid in 36 equal monthly instalments, the first one in a month's time. The interest rate is 6%, compounded monthly. Calculate the monthly instalment.

$$i = \frac{0.06}{12} = 0.005$$

$$A = \frac{12000 \times 0.005}{1-(1.005)^{-36}} = 365.06$$

### Exercise 2.4 (from Exercise Sheet 2)

A perpetuity pays £2,500 every year. The effective annual interest rate is 4%. Calculate its present value if (a) the first payment is in one year's time, (b) the first payment is today, (c) the first payment is in 10 years' time.

$$(a)\quad PV = \frac{2500}{0.04} = 62{,}500$$

$$(b)\quad PV = 2500 + 62500 = 65{,}000$$

$$(c)\quad PV = 62500 \times (1.04)^{-9} = 43{,}911.67$$

## Spreadsheet

[02-PresentValue.xlsx](../Spreadsheets/02-PresentValue.xlsx) The spreadsheet discounts cash flows three ways: a single future sum (Present Value tab), a bond's NPV/IRR buy decision (NPV & IRR), and a perpetuity converging to C/r (Perpetuities). Change the inputs in column B of each tab (rows 7–10), then look at the PVs in D14:D16, the NPV and IRR in B29:B34, and the perpetuity in B12 on the last tab.

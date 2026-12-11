# 5. Stochastic Rates
[Back to contents](../README.md)

## Summary
# 5.1 Fixed Interest Rate Model

Stochastic rates are interest rates that are uncertain in the future. They are modelled as random variables with a probability distribution. In a simple fixed interest rate model, the annual rate received is constant for the $n$ number of years. In reality, interest rates are continuously changing hence our rate we receive is uncertain thus we use stochastic rates. For example, if we deposit money into an account with a fixed rate model, we have an ending balance of $A = P\left(1+\frac{r}{n}\right)^{n}$. However, if we are uncertain about future rates and what rates we will receive annually, we can use the stochastic interest rate model by having many interest rates that we think are possibly going to be the market rate in the future and assign each rate a probability of it being the market rate. We then get an equation:

$$\mathbb{E}(A_n) = P \sum_{i=1}^{m} p_i\,(1+r_i)^n$$

where:

-  $m$ = the number of possible interest rates
-  $r_i$ = the interest rate $i$
-  $p_i$ = the probability assigned to that interest rate

Overall, the expected accumulated value can be represented by: $\mathbb{E}\big[P(1+R)^n\big] = P\,\mathbb{E}\big[(1+R)^n\big]$. As a note, Jensen's inequality states that $P\,\mathbb{E}\big[(1+R)^n\big] \ge P\,(1+\mathbb{E}[R])^n$, meaning that calculating expected accumulated value doesn't achieve the same value for both methods.

  







## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.

# 5. Stochastic Rates
[Back to contents](../README.md)

## Summary
# 5.1 Fixed Interest Rate Model

Stochastic rates are interest rates that are uncertain in the future. They are modelled as random variables with a probability distribution. In a simple fixed interest rate model, the annual rate received is constant for the $n$ number of years. In reality, interest rates are continuously changing hence our rate we receive is uncertain thus we use stochastic rates. For example, if we deposit money into an account with a fixed rate model, we have an ending balance of $A = P\left(1+\frac{r}{n}\right)^{n}$. However, if we are uncertain about future rates and what rates we will receive annually, we can use the stochastic interest rate model by having many interest rates that we think are possibly going to be the market rate in the future and assign each rate a probability of it being the market rate. We get an equation for the fixed rate model where a rate assigned is the rate you receive annually until maturity:

$$\mathbb{E}(A_n) = P \sum_{i=1}^{m} p_i\,(1+r_i)^n$$

where:

-  $m$ = the number of possible interest rates
-  $r_i$ = the interest rate $i$
-  $p_i$ = the probability assigned to that interest rate

Overall, the expected accumulated value can be represented by: $\mathbb{E}\big[P(1+R)^n\big] = P\,\mathbb{E}\big[(1+R)^n\big]$. As a note, Jensen's inequality states that $P\,\mathbb{E}\big[(1+R)^n\big] \ge P\,(1+\mathbb{E}[R])^n$, meaning that calculating the expected accumulated value doesn't yield the same value for both methods.

We can calculate the variance and standard deviation of the expected accumulated value as statistical measures:

$$\text{Var}(A_n) = \mathbb{E}(A_n^2) - \mathbb{E}(A_n)^2$$
$$\text{SD}(A_n) = \sqrt{\text{Var}(A_n)}$$

# 5.2 Varying Interest Rate Model

If the interest rate changes year on year, then we can use the varying interest rate model. We can model this model by:

$$A_n = P\prod_{i=1}^{n}(1+R_i)$$

where:

- $P$ = the deposit
- $R_i$ = the random interest rate for year $i$
- $\prod$ = multiply

We assume the random interest rate $R_i$ is independently and identically distributed. Independent interest rates do not give information about next year's interest rates. Identically distributed means that the interest rate follows a certain distribution every year. This makes the model easier to interpret however is not practical. The mean and variance of the varying interest model of the accumulated value can be denoted as:

$$\mathbb{E}[P S_n] = P\prod_{i=0}^{n-1}\big(1+\mathbb{E}[R_i]\big)$$

$$\text{Var}(PS_n) = P^2\Big(\mathbb{E}[S_n^2] - \big(\mathbb{E}[S_n]\big)^2\Big)$$

# 5.3 Growth of Regular Deposits

Previous examples: we invest cash into an account and don't deposit any more after the initial investment. If an investor has excess earnings which they want to invest at a later date, we can model their investment by doing:

$$A_i = (A_{i-1} + P_{i-1})(1 + R_i)$$

Where:

-  $A_{i-1}$ is the accumulated balance at time $i-1$
-  $A_i$ is the previous year's accumulated balance
-  $P_{i-1}$ is the additional amount deposited at time $i-1$
  
  The expected accumulated balance can be determined by using the equation:

  $$\mathbb{E}(A_i) = \big(\mathbb{E}(A_{i-1}) + P_{i-1}\big)(1+\mu)$$

  where $\mu$ is the expected interest rate.

  Additionally, if there are fixed annual contributions to an account, we can use the equation to determine the ending balance of the fund:

  $$\mathbb{E}(A_n) = P\sum_{j=1}^{n}(1+\mu)^j$$

# 5.4 Log-Normal Interest Rates

A random variable $Y$ is log-normally distributed $\ln Y \sim N(\mu, \sigma^2) \iff Y \sim \text{LogNormal}(\mu, \sigma^2)$ when its natural logarithm is normally distributed $\ln Y \sim N(\mu, \sigma^2) \iff Y \sim \text{LogNormal}(\mu, \sigma^2)$ where $Y = e^X$ and $Y = e^{X}, \qquad \text{where } X \sim N(\mu, \sigma^2)$. The random variable Y cannot take negative values since the natural logarithm of Y cannot take a negative value due to an error.

We can now find out the distribution of the growth factor due to the nature of the log-normal distribution. If the annual rates are denoted by $R_i$, then the growth factor will be $1+R_i$. We can assume the growth factors are log-normally distributed, giving us:

$$1 + R_i \sim \text{LogNormal}(\mu, \sigma^2)$$

If we find the product of independent log-normal variables, the output is also log-normally distributed; hence we can model the growth factor after n years as:

$$S_n = \prod_{i=0}^{n-1}(1+R_i) \sim \text{LogNormal}(n\mu,\, n\sigma^2)$$

We can find the cumulative distribution function of the accumulated growth factor as:

$$P(S_n \le x) = \Phi\!\left(\frac{\ln x - n\mu}{\sqrt{n}\,\sigma}\right)$$

where $\Phi$ is the cumulative distribution function of the standard normal distribution.

This method allows us to find the probability of an investor's capital reaching a certain return

## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.

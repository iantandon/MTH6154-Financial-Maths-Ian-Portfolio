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
Sarah wants to buy a new car in five years, which she expects to cost £25,000. She invests £20,000 today to pay for it.

Each year's growth factor $1 + R_i$ is independent and identically distributed, with

$$1 + R_i \sim \text{LogNormal}(0.05,\, 0.08^2)$$

1)  Find the distribution of the growth factor and of Sarah's savings after five years.
2)  What is the probability that Sarah will have enough money to buy the car?
3)  Find the mean value of her savings after five years.
4)  How much would Sarah need to invest today to be 95% sure she can afford the car? Explain what this means for her.

Q1)

$$S_n \sim \text{LogNormal}(n\mu,\, n\sigma^2)$$

With $n = 5$, $\mu = 0.05$ and $\sigma = 0.08$:

$$S_5 \sim \text{LogNormal}\big(5(0.05),\, 5(0.08^2)\big) = \text{LogNormal}(0.25,\, 0.032)$$

Her savings are $A_5 = 20000\,S_5$, so

$$\ln A_5 \sim N(\ln 20000 + 0.25,\; 0.032) = A_5 = \text{LogNormal}(10.1535,\; 0.032)$$

The standard deviation of $\ln S_5$ is $\sqrt{0.032} \approx 0.17889$.

Q2)

$$P(A_5 \ge 25000) = P\\left(S_5 \ge \tfrac{25000}{20000}\right) = P(S_5 \ge 1.25)$$

$$= 1 - \Phi\\left(\frac{\ln 1.25 - 0.25}{\sqrt{0.032}}\right) = 1 - \Phi\\left(\frac{0.22314 - 0.25}{0.17889}\right) = 1 - \Phi(-0.1501)$$

$$= \Phi(0.1501) = \textbf{0.5597}$$

Q3)

$$\mathbb{E}[A_5] = 20000\,e^{0.25 + 0.032/2} = 20000\,e^{0.266} \approx \textbf{£26,094.70}$$

Q4)

Let $P_0$ be the amount she invests. We need the probability of falling short to be 5%:

$$\Phi\\left(\frac{\ln(25000/P_0) - 0.25}{0.17889}\right) = 0.05$$

Since $\Phi^{-1}(0.05) \approx -1.64485$:

$$\ln\!\left(\frac{25000}{P_0}\right) = 0.25 - 1.64485(0.17889) = -0.04424$$
$$P_0 = 25000\,e^{0.04424} \approx \textbf{£26,130.80}$$

## Solved exercises

### Exercise 5.1 (from Exercise Sheet 5)

$R = 3\%$ with probability 0.3 and $3.5\%$ with probability 0.7. You deposit £$P$ for one year. Find the final amount and its expected value if (a) $R$ is continuously compounded; (b) $R$ is the effective rate.

$$(a)\quad Pe^{0.03} = 1.03045P \;(0.3), \qquad Pe^{0.035} = 1.03562P \;(0.7)$$
$$E = P(0.3e^{0.03} + 0.7e^{0.035}) = 1.03407P$$

$$(b)\quad 1.03P \;(0.3), \qquad 1.035P \;(0.7)$$
$$E = P(1 + 0.3(0.03) + 0.7(0.035)) = 1.0335P$$



### Exercise 5.2 (from Exercise Sheet 5)

Same $R$, continuously compounded. Find (a) $E(R)$; (b) $\exp(E(R))$; (c) $E(\exp(R))$; (d) should $E(\exp(R))$ be the same as $\exp(E(R))$?

$$(a)\quad E(R) = 0.3(0.03) + 0.7(0.035) = 0.0335$$

$$(b)\quad e^{0.0335} = 1.0340674$$

$$(c)\quad 0.3e^{0.03} + 0.7e^{0.035} = 1.0340702$$

(d) No. By Jensen's inequality ($e^x$ is convex), $E(e^R) > e^{E(R)}$.

## Spreadsheet

[05-StochasticRates.xlsx](../Spreadsheets/05-StochasticRates.xlsx): This file shows how uncertain interest rates change an investment's expected balance and risk. On Random Rates, the rate is drawn from three scenarios; change B7:B9 and the rates and probabilities in B13:C15, then look at the expected balance, SD, and Jensen gap in B20:C27. For log-normal, growth is log-normal; change B7:B11 and look at the expected and median values and the chance of reaching the target in B17:B25.

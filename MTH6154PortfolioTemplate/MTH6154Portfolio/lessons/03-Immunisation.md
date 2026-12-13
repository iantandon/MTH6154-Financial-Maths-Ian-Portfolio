# 3. Immunisation

[Back to contents](../README.md)

## Summary
We have seen how to work out the present value of future cash flows and how to compare them. However, the main assumption was that the interest rate was constant. 
This assumption is invalid in real markets as rates are ever-changing. This therefore creates huge uncertainty for many stakeholders. To help resolve this issue, in this lesson we look at immunisation. It is a technique used to make sure that changes in interest rates don't affect different stakeholders' assets and liabilities to be unbalanced.

## 3.1 Interest Rate Risk

Interest rate risk is where a change in interest rates causes a change in the value of the assets and liabilities of a stakeholder. An asset is a type of financial instrument that holds value for the owner. It may also provide positive cash flows for the investor. A liability is a financial obligation towards the counterparty. This is where the owner of the liability owes the counterparty capital. This capital can be given back all at once or in periodic cash flows, which essentially is a negative cash flow for the owner of the liability.

If there is a change in interest rates, there could be a risk that the value of assets and liabilities does not change by the same amount. This could be due to the asset and liability cash flows being at different time periods and the interest rates change by different amounts for each of those time periods. This is where stakeholders can use a technique called hedging to reduce the interest rate risk. Specifically, hedging interest rate risk is also called immunisation.

To find the present value of cash flows which have different rates at different time periods, we use the equation:

$$V(r)=\sum_{i=1}^{n}C_iD(t_i;r)$$

- $V(r)$ is the present value of the series of cash flows
- $C_i$ is the individual cash flows that occur at intervals
- $D(t_i;r)$ is the corresponding discount factor which occurs at $t_i$
- $r$ is the interest rate

We can measure how sensitive our present values are by using measurements such as Duration and Convexity.

## 3.2 Duration and Effective Duration 

Let us say there are two different investments which have the same present value. This does not mean that both of the investments have cash flows that are paid at the same time periods. This means that if there are changes in the interest rate, this could change the present value of both investments differently.  We use duration to help us understand the sensitivity of both investments to the interest rate.

Duration is the weighted average time at which payments in a series of cash flows occur. The weights depend on the present value of each cash flow, which is represented by $w_i=C_iD(t_i)$, where $C_i$ is the individual cash flow and $D(t_i)$ is the corresponding discount factor. A payment that has a large present value will cause the duration to be closer to the date of that payment. If all the cash flows are positive, the duration will fall between the first and last payment. The duration $(\tau)$ equation is:

$$\tau = \frac{\sum_{i=1}^{n} t_i \, C_i \, D(t_i)}{V(r)}$$

Effective duration measures how sensitive the present value of a series of cash flows is to a change in the interest rate.
The effective duration equation is:

$$\nu = -\frac{V'(r)}{V(r)}$$

We can see in the equation that the numerator is the first derivative of the present value of the series of cash flows. This measures the rate at which the present value changes as the interest rate changes. The denominator contains the original present value of the series of cash flows, which means that the effective duration is measured in years. This is done to compare the change year on year. We add a negative sign due to the relationship between the interest rates and whether it is a positive or negative cash flow. Ie if it's a positive cash flow, the effective duration will be positive. When duration is higher, that means there is greater exposure to the interest rate risk.

When continuous compounding occurs to the cash flows, the effective duration equals the duration ($\nu = \tau$). When there is annual or other frequency of compounding, we can write it as $$\nu = \beta\\tau$$ where $$\beta = \frac{1}{1+r/n}$$.

## 3.3 Convexity

When we work out duration, it gives us a linear relationship between the present value and interest rates; however, the relationship is not linear. Convexity measures the curvature of the duration relationship and allows us to accurately measure the change in present value due to interest rate changes.

Convexity equation is:

$$c=\frac{V''(r)}{V(r)}$$

where: 

- $V''(r) = \sum_{i=1}^{m} t_i^2\, C_i\, e^{-r t_i}$
- $V(r)=\sum_{i=1}^{n}C_iD(t_i;r)$
  
giving us:

$$c = \frac{\sum_{i=1}^{m} t_i^2\, C_i\, e^{-r t_i}}{\sum_{i=1}^{m} C_i\, e^{-r t_i}}$$

$V''(r)$ is the second derivative of the present value of the series of cash flows. This represents the rate of change of the rate of change in the present value with a change in the interest rate. This essentially measures the change in slope, which is measuring the curvature. We divide again by the original present value of the cash flows, which removes the units. We can therefore measure the change in the present value when the interest rate has small changes more accurately by using the equation:

$$V(r+\varepsilon) \approx V(r)\left(1 - \nu\,\varepsilon + \tfrac{1}{2}\,c\,\varepsilon^2\right)$$

where:

- $\epsilon$ is the small change in interest rate.
- $\nu\epsilon$ is the effective duration x change in interest rate.
- $\frac{1}{2}c\epsilon^2$ is convexity adjustment using the change in interest rate.

## 3.4 Redington Immunisation

Redington Immunisation is a risk management method that protects assets and liabilities from becoming unbalanced due to interest rate changes. This allows an institution's assets and liabilities to align so it doesn't cause shortfalls possibly causing default. Let us say the value of assets is $V_A(r_0)$ and value of liabilities is $V_A(r_0) = V_L(r_0)$ at the current interest rate $r_0$.For Redington Immunisation to be achieved, three conditions need to be followed:

1)  The zero order Immunisation condition: $$V_A(r_0) = V_L(r_0)$$ where at todays rate $r_0$ the value of assets are equal to the liabilities
2)  The first-order immunisation condition: $\nu_A = \nu_L$, where the effective duration of the assets and liabilities are equal. This makes the sensitivities of the rate of change of the present value of the assets and liabilities to interest equal.
3)  The convexity: $c_A \ge c_L$, where a small change in interest rates makes sure that the value of assets is higher than the value of liabilities

Redington immunisation has some flaws. If, for example, there are assets or liabilities that contain options within them, that could mean this method of risk management won't work, as there could be non-parallel changes in the yield curve, in which case you would have to use key rate duration. Additionally, we say that the institution is protected when there is a small change in the interest rate; hence, it may not be protected when there are large changes in the interest rate.

## My example
A pension fund needs to pay out a client in 4 years' time worth £50,000 pounds. The interest is continuously compounded at $r_0$ = 4%. To cover the liability, the fund plans to buy two zero-coupon bonds paying £$X$ at year 2 and £$Y$ at year 6.

(a) Find $P$ and $Q$ so that the fund satisfies the zero-order and first-order immunisation conditions?

Find the present value of liability:

$$V_L = 50000\,e^{-0.04 \times 4} = 50000\,e^{-0.16} = {£}42,607.19$$

As there is only a single payment, the liability duration = $\tau_L = 4$.

Zero-Order condition:

$$X e^{-.04 x 2} + Y e^{-.04 x 6} = 42{,}607.19$$

First-order condition:

$$\frac{2 P e^{-0.08} + 6 Q e^{-0.24}}{42{,}607.19} = 4$$

Therefore, we have a simultaneous equation:

$$X + Y = 42{,}607.19$$

$$2X + 6Y = 4(42{,}607.19)$$

where:
$$X = {£}23,077.91 {and} Y = {£}27,082.18$$

(b) Calculate the convexities $c_A$ and $c_L$, and decide whether the fund is Redington immune. Use the second-order approximation to estimate the fund's net surplus if rates rise by 1%?

Convexities:

$$c_L = 4^2 = 16, \qquad c_A = \frac{2^2 x + 6^2 y}{x + y} = \frac{4 + 36}{2} = 20$$

Since $c_A = 20 \ge c_L = 16$ and both earlier conditions hold, the fund is Redington immune.

If rates change by 1%:

$$V(r_0+\varepsilon) \approx \tfrac{1}{2}V_A(r_0)(c_A - c_L)\varepsilon^2 = \tfrac{1}{2}(42{,}607.19)(4)(0.01)^2 \approx \textbf{£8.52}$$


## Solved exercises

### Exercise 3.1 (from Exercise Sheet 3)

Find the duration of a perpetuity.

$$\beta = \frac{1}{1+r}, \qquad PV = \frac{C\beta}{1-\beta}, \qquad \sum tC\beta^t = \frac{C\beta}{(1-\beta)^2}$$

### Exercise 3.2 (from Exercise Sheet 3)

Suppose the nominal interest rate is 4% and is continuously compounded. Compute the present value, duration, effective duration, and convexity of: (a) an investment that pays you £1,000 at the end of year 2 and £500 at the end of year 3; (b) a liability that requires you to pay £1,500 at the end of years 3 and 4.

With continuous compounding, effective duration = duration.

$$P = \sum C_t e^{-0.04t}, \qquad \tau = \frac{\sum tC_te^{-0.04t}}{P}, \qquad c = \frac{\sum t^2C_te^{-0.04t}}{P}$$

(a)
$$P = 1000e^{-0.08} + 500e^{-0.12} = 923.12 + 443.46 = 1366.58$$
$$\tau = \frac{2(923.12)+3(443.46)}{1366.58} = 2.325$$
$$c = \frac{4(923.12)+9(443.46)}{1366.58} = 5.623$$

(b)
$$P = 1500e^{-0.12} + 1500e^{-0.16} = 1330.37 + 1278.23 = 2608.60$$
$$\tau = \frac{3(1330.37)+4(1278.23)}{2608.60} = 3.490$$
$$c = \frac{9(1330.37)+16(1278.23)}{2608.60} = 12.430$$

## Spreadsheet

[03-Immunisation.xlsx](../Spreadsheets/03-Immunisation.xlsx): This workbook shows interest-rate risk and how to hedge it across four tabs: assets vs liabilities as rates move (Interest Rate Risk), bond duration (Duration), convexity (Convexity), and splitting money between two bonds so a future liability is covered (Redington). Change the inputs in column B, rows 7–11, then look at the surplus in B30 and its rate table on the first tab; the results in B24:C30 on Duration; the approximation table from row 29 on Convexity; and whether it is Redington immune in cell B30 Redington.

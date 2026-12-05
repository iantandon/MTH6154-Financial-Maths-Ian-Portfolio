# 1. Interest rates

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

Duration is the weighted average time at which payments in a series of cash flows occur. The weights depend on the present value of each cash flow, which is represented by $w_i=C_iD(t_i)$, where $C_i$ is the individual cash flow and $D(t_i)$ is the corresponding discount factor. A payment that has a large present value will cause the duration to be closer to the date of that payment. If all the cash flows are positive, the duration will fall between the first and last payment. The duration equation is:

$$\tau = \frac{\sum_{i=1}^{n} t_i \, C_i \, D(t_i)}{V(r)}$$

- $\tau$ is duration

Effective duration measures how sensitive the present value of a series of cash flows is to a change in the interest rate.
The effective duration equation is:

$$\nu = -\frac{V'(r)}{V(r)}$$

We can see in the equation that the numerator is the first derivative of the present value of the series of cash flows. This measures the rate at which the present value changes as the interest rate changes. 



## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises

### Exercise 1.x (from Exercise Sheet 1)

Question, then your solution.

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.

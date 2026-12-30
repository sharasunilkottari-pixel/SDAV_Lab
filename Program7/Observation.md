# Observation

## **One-Sample t-Test**
### **<ins>Experiment: Comparing sample scores against a population mean (μ₀ = 70).</ins>**
Output:
- t-statistic = 2.1009, p-value = 0.0595
- Decision: FAIL TO REJECT H₀ (α = 0.05)
- Degrees of freedom (df) = 11, Sample mean (x̄) = 72.6667, Sample std (s) = 4.3970

Observations:
1. The sample mean of 72.67 is slightly higher than the hypothesized population mean of 70.
2. With a significance level of α = 0.05, the p-value of 0.0595 is greater than 0.05.
3. Therefore, there is insufficient statistical evidence to reject the null hypothesis.
4. The observed difference could reasonably occur due to random sampling variation.

Effect of varying parameters:
- Increasing the sample size (n) reduces the standard error and makes the test more sensitive to small differences.
- Changing the significance level (α) to 0.10 would cause H₀ to be rejected, since 0.0595 < 0.10.
- Moving the hypothesized mean (μ₀) further from the sample mean increases the magnitude of the t-statistic and lowers the p-value.

## **Two-Sample t-Test**
### **<ins>Experiment: Comparing the means of two independent groups (Group A vs. Group B).</ins>**
Output:
- t-statistic = 2.8649, p-value = 0.0103
- Decision: REJECT H₀ (α = 0.05)

Observations:
1. The two-sample independent t-test assumes equal variances (`equal_var=True`).
2. The p-value of 0.0103 is well below the 0.05 significance threshold.
3. Therefore, the null hypothesis that both groups share the same population mean is rejected.
4. This confirms a statistically significant difference between the scores of Group A and Group B.

Effect of varying parameters:
- Setting `equal_var=False` performs Welch's t-test, which adjusts degrees of freedom when group variances differ.
- Increasing the overlap between the two samples lowers the t-statistic and raises the p-value.
- Decreasing the significance level (α) to 0.01 would result in failing to reject H₀ (since 0.0103 > 0.01).

## **Paired t-Test**
### **<ins>Experiment: Blood pressure measurements before and after an intervention (one-tailed).</ins>**
Output:
- t-statistic = -22.5780, p-value = 0.0000
- Decision: REJECT H₀ (α = 0.05)
- Mean difference (after − before) = -7.1000

Observations:
1. The paired t-test evaluates the mean difference between matched observations from the same subjects.
2. On average, blood pressure decreased by 7.1 units after the intervention.
3. The very large negative t-statistic (-22.5780) and near-zero p-value strongly reject the null hypothesis.
4. This provides strong evidence that the intervention significantly reduced blood pressure.

Effect of varying parameters:
- Using a two-tailed test doubles the p-value, though the result would still remain highly significant.
- Larger consistency in the differences (smaller standard deviation) increases the magnitude of the t-statistic.
- If the after values fluctuated both above and below the before values, the mean difference would approach zero.

## **Chi-Square Goodness of Fit**
### **<ins>Experiment: Testing the fairness of a six-sided die over 300 rolls.</ins>**
Output:
- χ² statistic = 5.1600, p-value = 0.3967
- Decision: FAIL TO REJECT H₀ (α = 0.05)
- Critical value (df = 5, α = 0.05) = 11.0705

| Face | 1 | 2 | 3 | 4 | 5 | 6 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Observed | 52 | 48 | 45 | 55 | 60 | 40 |
| Expected | 50 | 50 | 50 | 50 | 50 | 50 |

Observations:
1. Under the null hypothesis of a fair die, each of the 6 faces is expected to appear 50 times.
2. The calculated χ² value of 5.1600 is smaller than the critical value of 11.0705.
3. Since the p-value (0.3967) is greater than 0.05, we fail to reject the null hypothesis.
4. The deviations between observed and expected counts are consistent with random chance, so the die appears fair.

Effect of varying parameters:
- Increasing the discrepancy between observed and expected counts increases the χ² statistic and decreases the p-value.
- Increasing the number of categories increases the degrees of freedom (df) and shifts the critical value higher.
- Lowering α raises the critical value threshold, making it harder to reject H₀.

## **Chi-Square Test of Independence**
### **<ins>Experiment: Testing the association between vaccination status and infection.</ins>**
Output:
- χ² statistic = 20.2800, p-value = 0.0000
- Decision: REJECT H₀ (α = 0.05)
- Degrees of freedom (df) = 1, Cramér's V = 0.2252

| Group | Infected | Not Infected |
| :--- | :---: | :---: |
| Vaccinated | 30 | 170 |
| Unvaccinated | 70 | 130 |

Observations:
1. The contingency table compares infection outcomes across two categorical groups.
2. The χ² statistic of 20.2800 with a p-value of 0.0000 strongly rejects the null hypothesis of independence.
3. This indicates a statistically significant association between vaccination status and infection.
4. Cramér's V of 0.2252 reflects a small-to-moderate effect size for the relationship.

Effect of varying parameters:
- Scaling up all table counts proportionally increases the χ² statistic and reduces the p-value while keeping Cramér's V unchanged.
- Making the infection proportions more similar across groups lowers both χ² and Cramér's V.
- Adding more rows or columns increases the degrees of freedom: df = (rows − 1)(cols − 1).

## **Visualization**
Graph observations:
1. **t vs. Normal Distribution:** As degrees of freedom (df) increase from 2 to 5 to 30, the t-distribution narrows and approaches the standard normal (Z) curve. Smaller df values have noticeably heavier tails.
2. **Paired t-Test (Blood Pressure):** Every subject's "After" score (red squares) sits below their "Before" score (blue circles), with parallel downward connecting lines showing a consistent reduction across all 10 individuals.
3. **GoF (Dice):** The blue observed bars stay relatively close to the salmon expected bars at 50, visually confirming why the goodness-of-fit test fails to reject fairness.

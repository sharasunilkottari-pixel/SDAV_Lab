# Observations

## **Normal Distribution**
Parameters:
- Mean (μ) = 0
- Standard deviation (σ) = 1
- Range of X = -4 to +4

Output: 68-95-99.7 Rule
| Range | Probability |
| :--- | :--- |
| -1 to +1 standard deviation | 68.27% |
| -2 to +2 standard deviations | 95.45% |
| -3 to +3 standard deviations | 99.73% |

Observations
1. The standard normal distribution has a mean of 0 and standard deviation of 1.
2. The distribution is symmetric and bell-shaped around the mean.
3. Approximately 68.27% of the values lie within one standard deviation of the mean.
4. Approximately 95.45% of the values lie within two standard deviations.
5. Approximately 99.73% of the values lie within three standard deviations.
6. The probability decreases as we move further away from the mean towards either tail.

Effect of varying parameters
A. Increasing the mean (μ):
- The entire bell-shaped curve shifts towards the right.
- The centre of the distribution moves to a higher value.
- The spread remains unchanged if the standard deviation is constant.
  
B. Decreasing the mean (μ):
- The curve shifts towards the left.
- The centre moves to a lower value.
  
C. Increasing standard deviation (σ):
- The curve becomes wider and flatter.
- The data becomes more spread out.
- More values are distributed further away from the mean.
  
D. Decreasing standard deviation (σ):
- The curve becomes narrower and taller.
- The data becomes more concentrated around the mean

## **Z-Score Standardization**
Parameters:
- Mean of exam scores = 70
- Standard deviation = 10
- Scores = 60, 70, 80, 90

Output:
| Score | Z-score | Percentile |
| :--- | :--- | :--- |
| 60 | -1.00 | 15.9% |
| 70 | 0.00 | 50.0% |
| 80 | 1.00 | 84.1% |
| 90 | 2.00 | 97.7% |

Formula: Z=(X-μ)/σ

Observations
1. Z-score measures how many standard deviations a value is away from the mean.
2. A score of 60 has a Z-score of -1, indicating it is one standard deviation below the mean.
3. A score of 70 has a Z-score of 0 because it is equal to the mean.
4. A score of 80 has a Z-score of +1, indicating it is one standard deviation above the mean.
5. A score of 90 has a Z-score of +2, indicating it is two standard deviations above the mean.
6. The percentile increases as the exam score increases.
7. Z-score standardization helps compare values using a common scale.

Effect of varying parameters
A. Increasing the mean:
- The Z-score of a fixed exam score decreases.
- The score becomes relatively lower compared to the average.

B. Decreasing the mean:
- The Z-score of a fixed exam score increases.
- The score becomes relatively higher compared to the average.

C. Increasing standard deviation:
- The absolute Z-score becomes smaller for the same distance from the mean.
- The score is considered less unusual.

D. Decreasing standard deviation:
- The absolute Z-score becomes larger.
- The score is considered further away from the average.

## **Exponential Distribution**
Parameter: λ=1

Output:
| Statistical property | Value |
| :--- | :--- |
| Mean | 1.0 |
| Variance | 1.0 |
| P(X > 2) | 0.135335 |
| P(X > 3 | X > 1) | 0.135335 |

Observations
1. The exponential distribution is used to model the waiting time between events.
2. The mean and variance are both equal to 1 when λ = 1.
3. The probability of waiting longer than 2 units is approximately 0.1353 (13.53%).
4. The probability of waiting longer than 3 units, given that the waiting time has already exceeded 1 unit, is also 0.1353.
5. This demonstrates the memoryless property of the exponential distribution.
6. The probability of longer waiting times decreases exponentially.

Effect of varying parameters
A. Increasing λ:
- The mean waiting time decreases.
- The distribution becomes steeper and more concentrated near zero.
- Events are expected to occur more frequently.

B. Decreasing λ:
- The mean waiting time increases.
- The distribution becomes flatter and more spread out.
- Longer waiting times become more likely.

## **Central Limit Theorem (CLT)**
Graph Observation:
1. For n = 5: The graph is positively skewed, with a long tail towards the right. The sample means are widely spread.
2. For n = 30: The graph becomes more symmetric and starts resembling a bell-shaped curve.
3. For n = 100: The distribution becomes approximately normal and is more concentrated around the mean of 1.
4. For n = 200: The graph becomes narrower and more symmetric, with most sample means concentrated close to 1.
5. The calculated means (1.011, 0.999, 1.002 and 1.001) are all very close to the theoretical mean of 1.
6. This demonstrates the Central Limit Theorem, which states that the distribution of sample means approaches a normal distribution as the sample size increases, under suitable conditions.

Effect of varying parameters
A. Increasing sample size (n):
- The histogram becomes more bell-shaped and symmetric.
- The spread of sample means decreases.
- The sample means become more concentrated around the population mean.
- The standard error decreases.

B. Decreasing sample size (n):
- The histogram becomes more skewed.
- The spread of sample means increases.
- The distribution is less likely to resemble a normal distribution, particularly for a skewed population.

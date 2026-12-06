# Observations

### **Binomial Distribution**
Parameters: (n=20,p=0.35)

1. The mean is 7, indicating that the expected number of successes is 7 out of 20 trials.
2. The variance is 4.55, showing the spread of the distribution around the mean.
3. The second moment is 53.55, representing the expected value of the square of the random variable.
4. The skewness is 0.1406, indicating that the distribution is slightly positively skewed.
5. The probability of getting at most 10 successes is 0.9468 (94.68%).
6. The probability of getting exactly 7 successes is 0.1844 (18.44%).
7. From the graph, the highest probability occurs around 7 successes, and the red dashed line represents the mean.

### **Poisson Distribution**
Parameters: (lambda = 1, 3, 5, 10)

1. The Poisson distribution is used to model the number of events occurring within a fixed interval.
2. The theoretical mean is equal to the parameter (lambda).
3. The simulated mean is approximately equal to the theoretical mean for all four values of (lambda).
4. As (lambda) increases, the distribution shifts towards higher numbers of events.
5. For smaller values of (lambda), the distribution is more concentrated towards zero.
6. From the graph, the distribution becomes more spread out and relatively symmetric as (lambda) increases.
  
Comparison of theoretical and simulated means:

| λ | Theoretical Mean | Simulated Mean |
| :--- | :---: | :---: |
| 1 | 1.0 | 0.97 |
| 3 | 3.0 | 3.0136 |
| 5 | 5.0 | 4.9876 |
| 10 | 10.0 | 10.0718 |

### **Geometric Distribution**
Parameter: (p=0.3)

Observations:
1. The geometric distribution represents the number of trials required to obtain the first success.
2. The mean is approximately 3.33, indicating that an average of 3.33 trials is required to achieve the first success.
3. The probability of getting success on the first trial is 0.3 (30%).
4. The probability that the first success occurs after 5 trials is 0.16807 (16.807%).
5. From the graph, the highest probability occurs at the first trial.
6. The probability decreases as the trial number increases, showing that the first success is more likely to occur in the earlier trials.

### **More information on graph**
#### **Binomial Graph:**
A. Varying n (number of trials), keeping p constant:
- Increasing n shifts the mean towards a higher number of successes.
- The distribution becomes wider because the variance increases.
- The graph becomes smoother and more symmetric for larger n.
- Decreasing n reduces the possible number of successes.
- The graph becomes narrower, with fewer bars.

B. Varying p (probability of success), keeping n constant:
- When p increases, the graph shifts towards the right because the expected number of successes increases.
- When p decreases, the graph shifts towards the left.
- At p = 0.5, the distribution is symmetric.
- For p below 0.5, it is positively skewed; for p above 0.5, it is negatively skewed.

#### **Poisson Graph:**
A. Increasing λ:
- The mean and variance both increase.
- The distribution shifts towards a higher number of events.
- The graph becomes wider and less concentrated around a single value.
- The distribution becomes more symmetric.

B. Decreasing λ:
- The mean and variance decrease.
- The graph shifts towards zero.
- Probability becomes concentrated around smaller event counts.
- The distribution becomes more positively skewed.

#### **Geometric Graph:**
A. Increasing p (probability of success):
- The probability of success on the first trial increases.
- The graph becomes steeper and decreases more rapidly.
- The expected number of trials decreases.
- A first success is more likely to occur in the earlier trials.

B. Decreasing p (probability of success):
- The probability of success on the first trial decreases.
- The graph becomes flatter and has a longer tail.
- The expected number of trials increases.
- More trials may be required before obtaining the first success.

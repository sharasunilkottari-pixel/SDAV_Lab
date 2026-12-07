# Observation

### **Classical Probability – Sample Space**
#### **<ins>Experiment: Tossing two coins simultaneously.</ins>**
Output: [('H', 'H'), ('H', 'T'), ('T', 'H'), ('T', 'T')]

Observations:
1. The sample space contains four possible outcomes when two coins are tossed.
2. Each outcome is equally likely, assuming the coins are fair.
3. The outcomes include two heads, one head and one tail in either order, and two tails.
4. Classical probability is calculated by dividing the number of favourable outcomes by the total number of possible outcomes.

Effect of varying parameters:
- If the number of coins increases, the number of possible outcomes increases exponentially.
- For n coins, the total number of outcomes is (2^n).
- For example, 3 coins produce 8 possible outcomes, while 4 coins produce 16.

#### **<ins>Experiment: Finding the probability of getting two heads when tossing two coins.</ins>**
Output: P(2 Heads) = 0.25 (25%)

Observations:
1. Only one outcome, (H, H), gives two heads.
2. There are four possible outcomes in total.
3. Therefore, the probability of obtaining two heads is 1/4 or 0.25.
4. This confirms that there is a 25% chance of getting two heads in a single experiment.
   
Effect of varying parameters:
- Increasing the number of coins changes the total number of possible outcomes.
- For example, the probability of getting all heads decreases as the number of coins increases.
- For n fair coins, the probability of getting all heads is (1/2^n).

### **Classical Probability – Dice Addition Rule**
#### **<ins>Experiment: Dice – Addition Rule of Probability</ins>**
- Event A: Getting an even number = 6.
- Event B: Getting a number greater than 3 = 6.
Output: P(A ∪ B) = 0.6667 (66.67%)\
**Formula: [P(A ∪ B)=P(A)+P(B)-P(A ∩ B)]**

Observations:
1. The probability of getting an even number is 0.5.
2. The probability of getting a number greater than 3 is also 0.5.
3. The intersection contains the outcomes 6, which are common to both events.
4. The addition rule subtracts the intersection to avoid counting common outcomes twice.
5. The probability of getting an even number or a number greater than 3 is 66.67%.

Effect of varying parameters:
- Changing the conditions of Event A or Event B changes the number of favourable outcomes.
- If the two events have more common outcomes, their intersection probability increases.
- If the events are mutually exclusive, their intersection is zero, and their probabilities can simply be added.
  
### **Empirical Probability**
#### **<ins>Experiment: Simulating coin tosses for different numbers of trials.</ins>**
Output:
| Number of trials ($n$) | Probability of Heads |
| :--- | :--- |
| 10 | 0.6000 |
| 100 | 0.4500 |
| 1,000 | 0.5050 |
| 10,000 | 0.4940 |

Observations:
1. Empirical probability is calculated using the actual results obtained from repeated experiments.
2. For 10 trials, the probability is 0.60, which differs considerably from the theoretical probability of 0.5.
3. As the number of trials increases, the empirical probability gets closer to 0.5.
4. At 10,000 trials, the probability is 0.494, which is very close to the theoretical value.
5. This demonstrates that experimental probability becomes more reliable with a larger number of trials.

Effect of varying parameters:
- Increasing the number of trials improves the accuracy of the estimated probability.
- Decreasing the number of trials causes greater fluctuations in the results.
- Increasing the number of trials does not guarantee that the probability will increase; instead, it tends to stabilize around the theoretical value.

### **Bayes' Theorem**
#### **<ins>Experiment: Medical Test Problem.</ins>** 
Given Parameter:
| Parameter | Value | Meaning |
| :--- | :--- | :--- |
| P(Disease) | 0.01 | 1% disease prevalence |
| P(Positive|Disease) | 0.99 | 99% sensitivity |
| P(Positive|No Disease) | 0.05 | 5% false-positive rate |

Output: 16.67% is the probability of having the disease given a positive test result.\
Formula: **P(D|P)= P(P|D) x P(D) / P(P)**

Observations:
1. The probability of a person having the disease before testing is only 1%.
2. The test has a high sensitivity of 99%, meaning it correctly identifies most people who have the disease.
3. There is still a 5% chance of receiving a positive result when the person does not have the disease.
4. Using Bayes' theorem, the probability of actually having the disease after receiving a positive result is 16.67%.
5. This shows that a positive test result does not necessarily mean that the person has the disease, especially when the disease is rare.

Effect of varying parameters:
- Increasing disease prevalence: The probability of having the disease after a positive test increases.
- Decreasing disease prevalence: The probability of having the disease after a positive test decreases.
- Increasing sensitivity: The probability of correctly identifying a person with the disease increases.
- Increasing the false-positive rate: The probability of actually having the disease after a positive result decreases.

### **Visualization**
Graph observations
1. The blue line represents the empirical probability of getting heads as the number of coin tosses increases.
2. The red dashed horizontal line represents the theoretical probability of 0.5 (50%).
3. Initially, the blue line fluctuates significantly because the number of trials is small.
4. As the number of trials increases, the fluctuations gradually decrease.
5. The empirical probability approaches and stabilizes around the theoretical probability of 0.5.
6. The graph demonstrates the Law of Large Numbers, which states that experimental probability approaches theoretical probability as the number of trials increases.
7. The X-axis uses a logarithmic scale, allowing us to observe changes across a wide range of trial numbers.

What happens when parameters are varied?
A. Increasing the total number of trials (n_total):
- The graph extends further towards the right.
- The empirical probability becomes more stable.
- The blue line gets closer to the theoretical probability of 0.5.
- Random fluctuations become smaller as the number of trials increases.

B. Decreasing the total number of trials (n_total):
- The graph covers a shorter range.
- The empirical probability shows greater fluctuations.
- The blue line may remain far from the theoretical probability.
- The results become less reliable.

C. Changing the probability of heads (p):\
Currently, the code uses p = 0.5, representing a fair coin.
- If p is increased to 0.7, the blue line will eventually stabilize around 0.7.
- If p is decreased to 0.3, the blue line will eventually stabilize around 0.3.
- The red reference line must also be changed to the new theoretical probability.

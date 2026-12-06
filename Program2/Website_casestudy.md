# Industry use cases for the Discrete Probability Distributions

## Link: [Go to website](https://sharasunilkottari-pixel.github.io/SDAV_Lab/Program2/)

### CASE 1:Manufacturing quality control - Analyze defective products on a production line. 

#### 1. Open the Binomial module in your Web application.
On opening the web application the following screen for binomial distributions pops up.
<img width="1432" height="727" alt="image" src="https://github.com/user-attachments/assets/60fb5fcb-4f4b-4e4d-87c8-4c33686b8e34" />

#### 2. Enter n = 20 and p = 0.05.
We can set the values to n=20 and p=0.05.
<img width="1345" height="625" alt="image" src="https://github.com/user-attachments/assets/00609fbc-58aa-4e57-9b79-02a019bcb1c8" />

#### 3. Calculate the mean, variance, and probability of exactly 2 defects.
On clicking update. The values of mean and variance is found, and then by setting the value of k to 2 we can find the probability of exactly 2 defects.
<img width="1242" height="632" alt="image" src="https://github.com/user-attachments/assets/4a2d613d-7e36-41e1-be81-45ebf89b366e" />
<img width="1187" height="605" alt="image" src="https://github.com/user-attachments/assets/81579106-3970-4ca0-ad9e-f6a4eb3344ea" />
From the created website we find that the mean = 1,variance = 0.95 and P(X=2) = 0.18867680.

#### 4. View the PMF graph. The horizontal axis represents the number of defects and the vertical axis represents the probability of each count.
<img width="1282" height="506" alt="image" src="https://github.com/user-attachments/assets/9b210e52-b14e-4d6f-9838-3d656d0d228b" />

#### 5. Change the defect probability from 0.05 to 0.10. Observe how the distribution shifts toward larger defect counts.
On changing the p value from 0.05 to 0.10 the graph changes to:
<img width="1280" height="501" alt="image" src="https://github.com/user-attachments/assets/873e6732-630c-4a94-8c37-9864f8b02442" />
We can observe that The probability mass function (PMF) shifts to the right as the expected number of defects doubles from 1 to 2. The distribution also spreads out more due to the higher variance.

#### 6. Open the Poisson module and enter λ = 5 for 100 inspected products. Compare the Poisson probabilities with the Binomial results.
<img width="1245" height="677" alt="image" src="https://github.com/user-attachments/assets/cbdb7412-00d9-473d-8ef2-03915737e288" />
On comparing Binomial(100,0.05) and Poisson(5) for 100 inspections:
<img width="722" height="160" alt="image" src="https://github.com/user-attachments/assets/d87a1846-7ddf-4330-9f9c-a65f994ce0d9" />

#### 7. Open the Geometric module and enter p = 0.05. Examine the probability of detecting the first defect on different inspection attempts.
<img width="1305" height="665" alt="image" src="https://github.com/user-attachments/assets/a2d7b228-7ca7-4699-973a-5d13361ae1bc" />
<img width="1292" height="527" alt="image" src="https://github.com/user-attachments/assets/805fd0ed-c45c-4b77-b079-81cd0243ebba" />

Table with probability values:\
<img width="722" height="315" alt="image" src="https://github.com/user-attachments/assets/d3cd9345-c679-432e-9add-d69f7ce947a3" />

#### 8. Write down the numerical results, graph observations, and an inference about the quality-control process.
#### Numerical Results:
For Binomial Distribution with n=20 and p=0.05 and with n=100 and p=0.05 respectively,
<img width="727" height="180" alt="image" src="https://github.com/user-attachments/assets/4915d439-e99b-4038-b302-e31cbc096524" />
<img width="717" height="180" alt="image" src="https://github.com/user-attachments/assets/d7cf4c54-c075-40a6-bc9d-3cdaf281e004" />

For Poisson Distribution with λ=5,\
<img width="722" height="177" alt="image" src="https://github.com/user-attachments/assets/91772be7-c36c-4055-a146-e4e4dd563602" />

For Geometric Distribution with p=0.05,\
<img width="722" height="97" alt="image" src="https://github.com/user-attachments/assets/1e2629fd-fc98-4a9a-860d-f582e0aaff0e" />
<img width="722" height="315" alt="image" src="https://github.com/user-attachments/assets/d3cd9345-c679-432e-9add-d69f7ce947a3" />

#### Graph Observation:
Binomial PMF Shape (p = 0.05): \
A binomial distribution with p = 0.05 (a rare 5% defect rate) has this shape for three direct reasons:\
1.Positively Skewed (Right-Skewed): Because defects are rare, outcomes cluster near zero on the left, leaving a long, thin tail extending to the right toward higher defect counts.\
2.Peak at X = 1 (Mode): For moderate sample sizes (around n = 20 to 38), finding exactly 1 defective unit is the single most likely outcome. \
3.Rapid Tapering: Each extra defect requires multiplying by another 0.05. That penalty quickly overwhelms the combination count, causing the chance of seeing 3, 4, or more defects to collapse toward zero.

Shift on Increasing p (from 0.05 to 0.10):\
The shape of the PMF changes in two specific ways:\
1.Shift to the Right (Mean Doubles):The expected value is E[X] = np.\
~At p = 0.05: E[X] = 20 *0.05 = 1.\
~At p = 0.10: E[X] = 20 *0.10 = 2.\
Because the center of mass moves from 1 to 2, the peak (mode) shifts to the right toward higher defect counts.\
2.Wider Spread (Variance Increases):\
The variance formula is Var(X) = np(1 - p).\
~At p = 0.05: Var(X) = 20(0.05)(0.95) = 0.95. \
~At p = 0.10: Var(X) = 20(0.10)(0.90) = 1.80.\
Because the variance nearly doubles, the distribution becomes flatter and more dispersed across a wider range of possible defect values.

Poisson Approximation:\
<img width="1232" height="522" alt="image" src="https://github.com/user-attachments/assets/f9cc614d-3c78-4dbe-8f0a-2c7279f4f53e" />
Rate parameter λ=5:The mean is centred precisely at 5, marked by the dashed red line.\
Twin modes at X = 4 and X = 5:Both values share the highest probability at roughly 17.5%.\
Mild right skew:The bulk of events clusters between 2 and 8, with a thin tail stretching out toward 13 and beyond.\
Rare extremes:Getting 0 events or more than 11 events is very unlikely.

Geometric PMF Curve: \
The distribution is strictly monotonically decreasing, showing that the probability of encountering the first defect is highest on the very first few inspections and decays exponentially over subsequent trials.

#### Inference about the Quality-Control Process:
1.Defects per batch (Binomial):\
In a standard batch of 2$, finding 2 or fewer defects is highly likely (92.45%), confirming the batch will generally have low defect counts under normal operating conditions.   
2.Defect counts over high volumes (Poisson):\
For large continuous inspection lots, the Poisson model (λ=5) serves as an accurate, computationally efficient approximation of defect counts. 
3.Waiting time to a defect (Geometric):\
With an expected value of E[X] = 20, quality inspectors should expect to test an average of 20 products before uncovering the first defective item.  


### CASE 2:Cloud operations and cybersecurity monitoring 

#### 1. Enter the data: Use the monitoring table to identify the failure rate and average alert count.
From the 12 monitoring intervals (10-minute intervals each):\
-> Total API Requests: 1200\
-> Total Failed Requests: 27\
-> Total Security Alerts: 36\
Therefore,\
<img width="732" height="156" alt="image" src="https://github.com/user-attachments/assets/4f0b8feb-8093-4b15-8ed8-39abaf9f935c" />

#### 2. Select Binomial: Set n = 100 and p = 0.0225 . Calculate the probability of exactly 3 failures and view the PMF.
<img width="1252" height="631" alt="image" src="https://github.com/user-attachments/assets/5d1de42a-6f02-44de-8418-6c9af0f18a47" />
<img width="1207" height="592" alt="image" src="https://github.com/user-attachments/assets/87b37be1-29bb-4604-993e-6ddcc12ad7df" />
<img width="1217" height="507" alt="image" src="https://github.com/user-attachments/assets/1985dfff-0fdd-417b-b4ec-efa512976403" />

#### 3. Select Poisson: Set λ = 3. Calculate the probabilities of 0, 1, 2, 3, and higher alert counts. View the graph.
<img width="1222" height="677" alt="image" src="https://github.com/user-attachments/assets/ea2498e1-e903-4363-bc7c-d9d8b6f59bb3" />
Probability values,
<img width="1881" height="544" alt="image" src="https://github.com/user-attachments/assets/29c8a473-6aa8-41f0-b27a-4eedb062b1e6" />
<img width="1251" height="530" alt="image" src="https://github.com/user-attachments/assets/89506658-392d-481f-9506-9551d4419a11" />

#### 4. Experiment with A: Compare λ = 2, λ = 3, and λ = 5. Observe how the distribution shifts as the average alert count increases.
For λ=2,\
<img width="1185" height="522" alt="image" src="https://github.com/user-attachments/assets/7d7fc848-3a14-4c38-ae15-fd1e50dcad6c" />
For λ=3,\
<img width="1251" height="530" alt="image" src="https://github.com/user-attachments/assets/de3dc962-6ff3-46a9-b881-4ba88f41fc09" />
For λ=5,\
<img width="1202" height="531" alt="image" src="https://github.com/user-attachments/assets/fe0b9263-4dcf-4cde-8f82-90e3ffcd755d" />

#### 5. Select Geometric: Set p = 0.8. Calculate the probability of success on the first, second, and third attempts.
<img width="1277" height="652" alt="image" src="https://github.com/user-attachments/assets/297eaa16-ba1c-4c2e-8f1c-6247a0cb4807" />
Probability of success on the first, second, and third attempts,
<img width="720" height="100" alt="image" src="https://github.com/user-attachments/assets/9a5e55bf-432c-4a67-a6c1-148e8a8f49fc" />

#### 6. Interpret the results: Discuss whether the calculated probabilities could help the operations team plan monitoring thresholds, investigate failures, or evaluate retry policies.
1.Failure Anomaly Detection (Binomial):\
In a batch of 100 requests, seeing more than 5 or 6 failures has a negligible probability under baseline operations (p = 0.0225). If failures exceed this, an investigation should trigger immediately.

2.Alert Thresholds (Poisson):\
Since observing 6 or more alerts in a 10-minute window has only an 8.4% probability under normal conditions, the operations team can set an automated alarm threshold at ≥6 or ≥7 alerts to minimize false positives while catching true anomalies.

3.Retry Strategy Optimization (Geometric):\
Because 99.2% of requests resolve within 3 attempts, setting a hard cap of 2 to 3 retries avoids wasting server resources or contributing to retry storms during severe outages.

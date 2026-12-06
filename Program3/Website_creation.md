
[Web Application Link](https://sharasunilkottari-pixel.github.io/SDAV_Lab/Program3/#/home)

### Prompt 1: Create the basic application
Create an interactive educational web application titled “Continuous Probability Distributions: Industry Applications” for undergraduate AIML students.\
Build a clean, responsive interface with a home page and three modules:\
Normal Distribution — Manufacturing Quality Control\
Exponential Distribution — Cloud Request Inter-arrival Time\
Central Limit Theorem — Warehouse Processing Time\
Use simple language suitable for beginners. Each module must include:\
1.Industry problem statement\
2.Input parameters\
3.Mathematical formula\
4.Interactive calculation section\
5.Dynamic visualization\
6.Interpretation of results\
Use Python only if the chosen framework supports it; otherwise use the framework's native numerical and charting libraries. Implement the application using the existing project setup and do not introduce unnecessary dependencies.\
For now, create the navigation and page layouts. Do not implement all calculations yet.

<img width="1917" height="866" alt="image" src="https://github.com/user-attachments/assets/dd870901-4574-480a-bf2e-43d69f63847f" />
<img width="1911" height="707" alt="image" src="https://github.com/user-attachments/assets/71b048b9-4143-4e7c-987e-4b16b0470714" />

### Prompt 2 — Implement the Normal Distribution Module
Implement the **Normal Distribution — Manufacturing Quality Control** module.\
Use these initial values:
- Target diameter = 10 mm
- Mean μ = 10 mm
- Standard deviation σ = 0.05 mm
- Lower specification limit = 9.90 mm
- Upper specification limit = 10.10 mm\
Allow students to interactively change μ, σ, lower limit, upper limit, and selected diameter.\

**Calculate:**
1. Probability density at the selected diameter.
2. Probability of diameter falling within specification limits.
3. Probability of diameter below the lower limit.
4. Probability of diameter above the upper limit.
5. Expected percentage of defective products.\
Use the Normal CDF for probability calculations.

**Visualization:**
- Display a dynamic bell-shaped normal distribution curve.
- Shade acceptable and defective regions in different colors.
- Mark the mean and specification limits.
- Update the graph and calculations whenever inputs change.

**Validation:**
- Standard deviation must be positive.
- Lower limit must be less than upper limit.
- Validate all numerical inputs.
- 
**Display and explanation:**
- Show formulas, substituted values, answers, and units.
- Display probabilities in decimal and percentage formats.
- Explain the normal distribution, mean, standard deviation, and defective-product probability in simple language.
- Provide quality-control interpretations using the shaft diameter example.

Use existing numerical and charting libraries without unnecessary dependencies. Maintain the same clean, responsive design as the other modules.

<img width="1917" height="862" alt="image" src="https://github.com/user-attachments/assets/e2a0fe5f-d0ff-4dc7-bdb8-b3a117aa28d2" />
<img width="1581" height="536" alt="image" src="https://github.com/user-attachments/assets/666535c0-93c7-4a13-aebb-3910f29ece7f" />
<img width="1712" height="522" alt="image" src="https://github.com/user-attachments/assets/28465c2e-7e88-4544-a347-ae3b93f311d4" />
<img width="1642" height="567" alt="image" src="https://github.com/user-attachments/assets/a06f95af-092b-4c27-be76-324eea603ca8" />

### Prompt 3 — Implement the Exponential Distribution Module
Implement the **Exponential Distribution — Cloud Request Inter-arrival Time** module.\
Use this initial value:
- Arrival rate λ = 12 requests per minute.

Allow students to interactively change:
- Arrival rate λ (requests per minute).
- Time threshold t (seconds).
- Conditional probability thresholds t₁ and t₂ (seconds).

**Calculate:**
1. Mean inter-arrival time = 1/λ.
2. Variance = 1/λ².
3. Probability P(T ≤ t).
4. Probability P(T > t).
5. Conditional probability P(T > t₂ | T > t₁), where t₂ ≥ t₁.

Convert seconds and minutes correctly and use consistent units.

**Visualization:**
- Display a dynamic exponential probability density curve.
- Shade the relevant probability regions.
- Mark the selected time threshold.
- Update calculations and graph immediately whenever inputs change.

**Validation:**
- Arrival rate must be positive.
- Time thresholds must be non-negative.
- Ensure t₂ ≥ t₁.
- Validate all numerical inputs.

**Display and explanation:**
- Show formulas, substituted values, numerical answers, and units.
- Display probabilities in decimal and percentage formats.
- Explain the exponential distribution and memoryless property in simple language.
- Provide interpretations using the cloud request-arrival example.
- Clearly state that the model assumes a constant-rate Poisson arrival process.
- Do not describe inter-arrival time as server response time.

Use existing numerical and charting libraries without unnecessary dependencies. Maintain the same clean, responsive design as the other modules.


<img width="1917" height="647" alt="image" src="https://github.com/user-attachments/assets/9ba482f6-ef28-4fd9-b53c-05e30f063a5c" />
<img width="1761" height="522" alt="image" src="https://github.com/user-attachments/assets/22d2922d-6060-445d-a5f1-5026e5e0a369" />
<img width="1495" height="512" alt="image" src="https://github.com/user-attachments/assets/f95a5a7b-a00b-4662-a678-0333afe9a012" />
<img width="1666" height="597" alt="image" src="https://github.com/user-attachments/assets/e0eef798-f34f-4c44-a2f8-a8c4e18d7fc4" />


### Prompt 4 — Implement an Interactive Central Limit Theorem (CLT) Module
Implement the **Central Limit Theorem — Warehouse Processing Time** module.\
Use this illustrative example:
- Population mean μ = 20 minutes
- Population standard deviation σ = 6 minutes
- Sample size n = 36 orders

Allow students to interactively change:
- Population mean μ
- Population standard deviation σ
- Sample size n
- Lower and upper processing-time thresholds

**Calculate:**
1. Mean of sampling distribution = μ.
2. Standard error = σ / √n.
3. Variance of sampling distribution = σ² / n.
4. Probability that the sample mean is below a selected value.
5. Probability that the sample mean lies between two selected values.
6. Probability that the sample mean exceeds a selected value.\
Use the Standard Normal CDF for probability calculations.

**Visualization requirements:**
- Display a dynamic bell-shaped curve of the sampling distribution.
- Shade the probability regions based on the selected thresholds.
- Compare sampling distributions for n = 4, n = 16, and n = 36.
- Show how increasing sample size makes the curve narrower around the population mean.\
**When any input changes,** immediately update all calculations, graphs, and probability regions.

**Validation requirements:**
- Standard deviation must be positive.
- Sample size must be a positive integer.
- Lower threshold must be less than upper threshold.

**Display requirements:**
- Show formulas, substituted values, numerical answers, and units.
- Display probabilities in decimal and percentage formats.
- Provide simple interpretations using the warehouse example.
- Explain the Central Limit Theorem, sampling distribution, and standard error in beginner-friendly language.\
**Important:** Clearly distinguish individual order processing times from sample average processing times. Explain that the sampling distribution becomes approximately normal as sample size increases, subject to CLT conditions. If the population is normally distributed, the sampling distribution is normal for any positive sample size.

Use existing numerical and charting libraries without adding unnecessary dependencies. Maintain the same clean, responsive design as the other modules.

<img width="1902" height="530" alt="image" src="https://github.com/user-attachments/assets/3160573b-e4bf-468a-bc0e-a0a02bc43214" />
<img width="1560" height="525" alt="image" src="https://github.com/user-attachments/assets/f019746e-cbab-4017-b9b4-e81fc67e25ae" />
<img width="1527" height="507" alt="image" src="https://github.com/user-attachments/assets/50bdc4d9-926c-44c8-a18f-424a2fd0a623" />
<img width="1587" height="700" alt="image" src="https://github.com/user-attachments/assets/882deeab-4c06-4831-a246-16897df6648e" />


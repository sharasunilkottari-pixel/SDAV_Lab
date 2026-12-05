# Prompts used to create Application using vibe coding

### Creating home page for application and Binomial Distribution page
#### Prompt 1:
Create a simple educational web application for an undergraduate AIML laboratory.\
Title: Discrete Probability Distributions
The application will eventually contain:
1. Binomial Distribution
2. Poisson Distribution
3. Geometric Distribution
For now, implement only the basic application structure and the Binomial Distribution module.
Keep the UI simple and clean. Do not add unnecessary features.
Create a navigation/header with:
- Home
- Binomial
- Poisson
- Geometric
Only the Binomial page needs to be functional at this stage.
<img width="1435" height="787" alt="image" src="https://github.com/user-attachments/assets/498f731e-6f37-4212-af38-37ce3ebc1b47" />
<img width="1416" height="771" alt="image" src="https://github.com/user-attachments/assets/e8ef03fc-e6be-4d25-94f8-2a76b4239cbd" />
<img width="1425" height="782" alt="image" src="https://github.com/user-attachments/assets/8d3bd9c2-4e17-4ad8-b0fc-99edad2b3848" />
<img width="1422" height="780" alt="image" src="https://github.com/user-attachments/assets/8e6b1c61-1fc5-41e6-9b73-17a01b9d138f" />

#### Prompt 2:
Now to the existing above application Implement the Binomial Distribution section.\
Add two input controls:
- Number of trials n
- Probability of success p
Set default values:
n = 20
p = 0.35
Validate the inputs:
- n must be a positive integer
- p must be between 0 and 1
Display the selected values clearly.
Do not add simulation yet.
<img width="1417" height="787" alt="image" src="https://github.com/user-attachments/assets/bdafb8f1-679c-4e8c-bf9d-af2f4eb045a6" />

#### Prompt 3:
Add the Binomial probability calculations using the selected n and p.
Calculate and display:
- Mean
- Variance
- Standard deviation
- Second moment E[X²]
- Skewness\
Use the following formulas:\
- Mean: np
- Variance: np(1-p)
- Second moment E[X²]: Variance + Mean²
- Skewness: (1-2p) / sqrt(np(1-p))\
Display the results in simple statistic cards.\
For the default values n=20 and p=0.35, verify that the mean is 7 and variance is 4.55.
<img width="1421" height="727" alt="image" src="https://github.com/user-attachments/assets/70ff3952-6a01-4ca0-8c69-2d30db935c6a" />

#### Prompt 4:
Add a Binomial PMF calculator. For:\
X ~ Binomial(n,p)\
Calculate: P(X = k)\
Allow the student to enter k.\
Validate that: 0 <= k <= n\
Display the probability clearly.\
Also display the mathematical expression: P(X=k) = C(n,k) p^k (1-p)^(n-k)\
Explain in one simple sentence what the result means.
<img width="1267" height="612" alt="image" src="https://github.com/user-attachments/assets/bc62b695-e9e7-4907-8ce4-303150fdc157" />

#### Prompt 5:
Add a Binomial CDF calculator.\
Allow the student to enter k.\
Calculate: P(X <= k)\
Also calculate: P(X > k) = 1 - P(X <= k)\
Display both results.\
Explain: “P(X <= k) means the probability of getting k or fewer successes.”
<img width="1162" height="596" alt="image" src="https://github.com/user-attachments/assets/b794d13c-062b-47f8-ad49-cd24d9800367" />

#### Prompt 6:
Add a bar chart showing the Binomial PMF.\
X-axis: Number of successes X\
Y-axis: Probability P(X)\
Plot values for: X = 0, 1, 2, ..., n\
Use the current values of n and p.\
Add a vertical dashed reference line at the mean.\
Add a tooltip showing: X = value and P(X=value) = probability\
Update the graph automatically whenever n or p changes
<img width="1432" height="727" alt="image" src="https://github.com/user-attachments/assets/60fb5fcb-4f4b-4e4d-87c8-4c33686b8e34" />
<img width="1242" height="495" alt="image" src="https://github.com/user-attachments/assets/518072c1-9f02-461b-9a01-aa84f3fe66f7" />
<img width="1212" height="601" alt="image" src="https://github.com/user-attachments/assets/f436b3e9-948c-4fc2-80f9-457262ee533a" />
<img width="1192" height="622" alt="image" src="https://github.com/user-attachments/assets/15a649f8-05db-4ab0-8e22-727edcbcd1ce" />

### Creating Poisson Distribution page
#### Prompt 1:
Now to the existing above application, implement the Poisson Distribution section.\
Add two input controls:
- Average rate of occurrence (λ)
- Number of occurrences (x)\
Set default values: λ = 5 and x = 3\
Validate the inputs:
- λ must be greater than 0
- x must be a non-negative integer\
Display the selected values clearly.\
Implement the Poisson Distribution formula: P(X = x) = (e^(-λ) × λ^x) / x!\
Display the probability distribution graph and corresponding probability values.\
Do not add simulation yet.
<img width="1387" height="627" alt="image" src="https://github.com/user-attachments/assets/1a04b618-115b-4246-beaf-9a8c0fb1574c" />
<img width="1242" height="536" alt="image" src="https://github.com/user-attachments/assets/fe06f175-a4d4-406f-bc68-469ce81eff2e" />

#### Prompt 2:
Add the Poisson probability calculations using the selected λ and x.\
Calculate and display:
- Mean
- Variance
- Standard deviation
- Second moment E[X²]
- Skewness

Use the following formulas:
- Mean: λ
- Variance: λ
- Standard deviation: sqrt(λ)
- Second moment E[X²]: λ² + λ
- Skewness: 1/sqrt(λ)

Display the results in simple statistic cards.\
For the default value λ=5, verify that the mean and variance are both 5.
<img width="1396" height="792" alt="image" src="https://github.com/user-attachments/assets/daef68d2-6bc8-46d2-9b9e-e4938840c348" />

#### Prompt 3:
Add a Poisson PMF calculator. For: X ~ Poisson(λ)\
Calculate: P(X = k)\
Allow the student to enter k.\
Validate that: k must be a non-negative integer.\
Display the probability clearly.\
Also display the mathematical expression: P(X=k) = (e^(-λ) × λ^k) / k!\
Explain in one simple sentence what the result means.
<img width="1207" height="637" alt="image" src="https://github.com/user-attachments/assets/7c2a36c3-4dc4-4eaf-bcb2-a351d6be3166" />

#### Prompt 4:
Add a Poisson CDF calculator. Allow the student to enter k.\
Calculate: P(X <= k)\
Also calculate: P(X > k) = 1 - P(X <= k)\
Display both results.\
Explain: “P(X <= k) means the probability of observing k or fewer occurrences.”
<img width="1187" height="642" alt="image" src="https://github.com/user-attachments/assets/793c44e9-7a9e-4f43-b1cb-1eabc526ba6c" />

#### Prompt 5:
Add a bar chart showing the Poisson PMF.
- X-axis: Number of occurrences (X)
- Y-axis: Probability P(X)
- Plot values for: X = 0, 1, 2, ..., up to a suitable range.
- Use the current value of λ.
- Add a vertical dashed reference line at the mean.
- Add a tooltip showing: X = value and P(X=value) = probability.
- Update the graph automatically whenever λ changes.
<img width="1417" height="777" alt="image" src="https://github.com/user-attachments/assets/cd8079dd-2cc9-404d-b3f2-c4ca9a381328" />
<img width="1257" height="527" alt="image" src="https://github.com/user-attachments/assets/76e17e66-8a45-401c-9411-6c9438003197" />
<img width="1230" height="462" alt="image" src="https://github.com/user-attachments/assets/adc78d79-029b-4bb8-8aff-a558ea9e9cf3" />
<img width="1225" height="637" alt="image" src="https://github.com/user-attachments/assets/c10c16ff-68cb-4844-b78f-79bab7c43c89" />
<img width="1232" height="647" alt="image" src="https://github.com/user-attachments/assets/5e16c63b-647f-42aa-9217-e05eb1696cf4" />

### Creating Geometric Distribution page
#### Prompt 1:
Now to the existing above application, implement the Geometric Distribution section.\
Add two input controls:\
- Probability of success p
- Maximum number of trials n\
Set default values: p = 0.35 and n = 20\
Validate the inputs:
- p must be greater than 0 and less than or equal to 1
- n must be a positive integer\
Display the selected values clearly.
Implement the Geometric Distribution formula: P(X = x) = (1 - p)^(x - 1) × p\
Display the probability distribution graph and corresponding probability values.\
Do not add simulation yet.
<img width="1786" height="747" alt="image" src="https://github.com/user-attachments/assets/eba32d54-5bed-465a-b503-43a951806de1" />
<img width="1197" height="782" alt="image" src="https://github.com/user-attachments/assets/f289b527-84d9-4e03-8101-bead3d82afeb" />

#### Prompt 2:
Add the Geometric probability calculations using the selected p and n.\
Calculate and display:
- Mean
- Variance
- Standard deviation
- Second moment E[X²]
- Skewness
  
Use the following formulas:
- Mean: 1/p
- Variance: (1-p)/p²
- Standard deviation: sqrt(1-p)/p
- Second moment E[X²]: Variance + Mean²
- Skewness: (2-p)/sqrt(1-p)

Display the results in simple statistic cards.\
For the default values p=0.35 and n=20, verify that the mean is approximately 2.8571 and variance is approximately 5.3061.
<img width="1402" height="757" alt="image" src="https://github.com/user-attachments/assets/2da5b981-fadd-44c8-83ec-f6fdaaa13181" />

#### Prompt 3:
Add a Geometric PMF calculator. For: X ~ Geometric(p)\
Calculate: P(X = k)\
Allow the student to enter k.\
Validate that: k must be a positive integer.\
Display the probability clearly.\
Also display the mathematical expression: P(X=k) = (1-p)^(k-1) × p\
Explain in one simple sentence what the result means.
<img width="1186" height="662" alt="image" src="https://github.com/user-attachments/assets/86b33cb4-9ae9-4bb3-a8dd-1624121e45ba" />

#### Prompt 4:
Add a Geometric CDF calculator. Allow the student to enter k.\
Calculate: P(X <= k)\
Also calculate: P(X > k) = (1-p)^k\
Display both results.\
Explain: “P(X <= k) means the probability that the first success occurs within k trials.”
<img width="1182" height="657" alt="image" src="https://github.com/user-attachments/assets/a97d46dc-a097-4f97-9698-b282d44d2e7c" />

#### Prompt 5:
Add a bar chart showing the Geometric PMF.
- X-axis: Number of trials until first success (X)
- Y-axis: Probability P(X)
- Plot values for: X = 1, 2, 3, ..., n
- Use the current values of p and n.
- Add a vertical dashed reference line at the mean.
- Add a tooltip showing: X = value and P(X=value) = probability.
- Update the graph automatically whenever p or n changes.
<img width="1392" height="766" alt="image" src="https://github.com/user-attachments/assets/4e8b0d52-cb1e-4e66-8e48-47962c8eaff7" />
<img width="1182" height="530" alt="image" src="https://github.com/user-attachments/assets/a6733002-3834-4b0b-ac16-7a715a3e6c3a" />
<img width="1257" height="662" alt="image" src="https://github.com/user-attachments/assets/acb212f9-d646-47af-97a5-e9b80b59a273" />
<img width="1186" height="671" alt="image" src="https://github.com/user-attachments/assets/f3de9c8a-b4be-41b6-9c04-c5f31daa8014" />











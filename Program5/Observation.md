# Observations

## **Pearson Correlation Coefficient**
r = 0.998829\
Output:
- Manual Pearson correlation = 0.998829.
- SciPy Pearson correlation = 0.998829.
- p-value = 0.000000 (rounded to six decimal places).

Observations:
1. Pearson correlation measures the strength and direction of the linear relationship between two variables.
2. The correlation coefficient of 0.998829 indicates an extremely strong positive correlation between study hours and exam marks.
3. This means that as study hours increase, exam marks also tend to increase.
4. Both the manual calculation and SciPy produce identical results, confirming the correctness of the calculation.
5. The very small p-value indicates that the observed correlation is statistically significant.

Effect of varying parameters
- Increasing positive correlation: The value of r moves closer to +1, indicating a stronger positive relationship.
- Decreasing positive correlation: The value moves towards 0, indicating a weaker linear relationship.
- Negative correlation: The value moves towards -1, indicating that one variable tends to decrease as the other increases.
- Adding random noise: The correlation generally becomes weaker.
Important: Pearson's correlation coefficient ranges from -1 to +1.

## **Regression Coefficients**
Output:
| Coefficient | Value |
| :--- | :--- |
| Y on X ($b_{yx}$) | 4.6703 |
| X on Y ($b_{xy}$) | 0.2136 |
| $R^2$ | 0.9977 |

Observations:
1. Regression coefficients describe how one variable changes in relation to another.
2. The Y-on-X coefficient of 4.6703 indicates that marks increase by approximately 4.67 for every additional study hour according to the fitted regression model.
3. The X-on-Y coefficient of 0.2136 indicates the estimated change in study hours for a one-mark increase in the regression of X on Y.
4. The product of the two regression coefficients equals the square of the Pearson correlation coefficient.
5. The R² value of 0.9977 indicates that approximately 99.77% of the variation in exam marks is explained by the linear regression model.

Effect of varying parameters
- Increasing the positive regression slope: The regression line becomes steeper.
- Decreasing the slope: The regression line becomes flatter.
- Changing the data values: The regression coefficients and R² value may change.
- Increasing data scatter: R² generally decreases.

## **Regression Equations**
Output: \
Y on X: y = 4.6703x + 36.4066
X on Y: x = 0.2136y - 7.7600

Observations:
1. Two regression equations are calculated to represent the relationship between study hours and exam marks.
2. The Y-on-X equation predicts exam marks based on study hours.
3. The X-on-Y equation predicts study hours based on exam marks.
4. Both regression lines pass through the point of averages $$(\bar{x}, \bar{y})$$.
5. The positive slopes indicate a positive relationship between the two variables.
   
Effect of varying parameters
- Increasing the regression slope makes the line steeper.
- Decreasing the regression slope makes the line flatter.
- Changing the intercept shifts the line vertically or horizontally, depending on the equation.
- Changes in the dataset affect the position and slope of the regression lines.
  
## **Prediction**
Input: Study hours = 7.5\
Predicted marks = 71.43

Observations:
1. The regression equation is used to predict exam marks for a given number of study hours.
2. For 7.5 hours of study, the predicted exam score is 71.43.
3. The prediction is obtained by substituting 7.5 into the Y-on-X regression equation.
4. The result provides an estimate based on the existing relationship between study hours and exam marks.
5. Since 7.5 lies within the observed study-hour range, this is an interpolation rather than an extrapolation.

Effect of varying parameters
- Increasing study hours increases the predicted marks because the regression slope is positive.
- Decreasing study hours reduces the predicted marks.
- Changing the regression coefficients changes the predicted result.

## **Spearman Rank Correlation**
ρ = 0.842424\
Data: Rankings provided by Judge A and Judge B.

Output:
- Manual Spearman correlation = 0.842424.
- SciPy Spearman correlation = 0.842424.
  
Observations:
1. Spearman rank correlation measures the strength and direction of the relationship between two sets of rankings.
2. The coefficient of 0.842424 indicates a strong positive relationship between the rankings given by the two judges.
3. Both judges show considerable agreement in their ranking patterns.
4. The difference in rankings indicates that the judges do not completely agree on every position.
5. The manual calculation and SciPy produce identical results, confirming the calculation.

Effect of varying parameters
- Increasing agreement: The Spearman coefficient moves closer to +1.
- Decreasing agreement: The coefficient moves towards 0.
- Opposite rankings: The coefficient moves towards -1.
- Changing individual ranks: The coefficient changes depending on the differences between the rankings.

## **Visualization – Comparison of Graphs**
GRAPH OBSERVATIONS

Graph 1: Regression Lines
1. The blue points represent the original study hours and exam marks.
2. The red line represents the regression of Y on X.
3. The green line represents the regression of X on Y.
4. The black star represents the intersection of the two regression lines at their mean values.
5. Both regression lines show an increasing trend, indicating a positive relationship.
6. The points lie close to the regression lines, indicating a strong linear relationship.

Graph 2: Residual Plot
1. The purple points represent the residuals, which are the differences between actual and predicted marks.
2. The red dashed horizontal line represents zero residual error.
3. Points above the zero line indicate that the model underpredicts the actual marks.
4. Points below the zero line indicate that the model overpredicts the actual marks.
5. Residuals close to zero indicate smaller prediction errors.
6. The residuals are relatively small, suggesting that the regression model fits the data well.

Graph 3: Spearman Rank Plot
1. The green points represent the rankings given by Judge A and Judge B.
2. The red dashed line represents perfect agreement between the two judges.
3. Points closer to the red line indicate greater agreement in rankings.
4. The points generally follow an increasing trend, indicating a strong positive rank correlation.
5. The Spearman coefficient of 0.8424 confirms considerable agreement between the two judges.

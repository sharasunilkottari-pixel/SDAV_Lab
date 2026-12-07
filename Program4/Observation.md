# Observations

## **Linear Fit**
R² = 0.5344\
Output: y=1.4490x+6.7238

Observations:
1. The linear regression model fits a straight line through the generated data points.
2. The slope is 1.4490, indicating that Y increases as X increases.
3. The intercept is 6.7238, representing the predicted Y value when X is zero.
4. The R² value of 0.5344 indicates that the model explains approximately 53.44% of the variation in the data.
5. The relatively low R² value is due to the random noise in the generated dataset.
6. The fitted line captures the overall increasing trend but does not pass through every data point.

Effect of varying parameters
- Increasing noise: Data points become more scattered, reducing the R² value.
- Decreasing noise: Data points move closer to the fitted line, increasing R².
- Increasing slope: The fitted line becomes steeper.
- Changing intercept: The fitted line shifts vertically without changing its slope.

## **Quadratic Fit**
R² = 0.9765\
Parameters:
- X range = -3 to +3
- Number of data points = 25
- Actual relationship: \(y=1.5x^2-2x+3\)
- Random noise with standard deviation 1 is added.

Output: y=1.5108x^2-2.0773x+2.7127

Observations:
1. The quadratic model fits the data using a second-degree polynomial equation.
2. The graph forms a parabolic curve rather than a straight line.
3. The coefficient of x^2 is positive, indicating that the parabola opens upwards.
4. The R² value of 0.9765 indicates that the model explains approximately 97.65% of the variation in the data.
5. The fitted curve closely follows the generated data points.
6. The high R² value indicates that the quadratic model provides a very good fit.

Effect of varying parameters
- Increasing the coefficient of x^2: The parabola becomes narrower and steeper.
- Decreasing the coefficient of x^2: The parabola becomes wider.
- Changing the coefficient of x: The position of the vertex changes.
- Changing the constant: The curve shifts vertically.
- Increasing random noise: The data points become more scattered and R² generally decreases.

## **Exponential Fit**
R² = 0.9943
Parameters:
- X range = 0 to 3
- Number of data points = 20
- Actual relationship: y=2*e^0.8x
- Random noise with standard deviation 0.5 is added.
  
Output:y=1.8999*e^0.8231x

Observations:
1. The exponential model represents data that increases or decreases exponentially.
2. The graph shows a rapidly increasing trend as X increases.
3. The fitted exponential curve closely follows the generated data points.
4. The coefficient 1.8999 represents the initial scaling factor.
5. The exponent coefficient 0.8231 indicates the growth rate.
6. The R² value of 0.9943 indicates that the model explains approximately 99.43% of the variation in the data.
7. Among the four models, the exponential model gives the highest R² value for this dataset.

Effect of varying parameters
- Increasing the growth rate (b): The curve rises more rapidly.
- Decreasing the growth rate (b): The curve grows more slowly.
- Increasing the initial value (a): The curve shifts upwards proportionally.
- Decreasing the initial value (a): The curve starts at a lower value.
- Increasing random noise: The data points become more scattered and the fit generally becomes less accurate.

## **Power Fit**
R² = 0.9831
Parameters:
- X range = 0.5 to 5
- Number of data points = 20
- Actual relationship: y=1.5*x^2.3
- Random noise with standard deviation 0.5 is added.

Output: y=2.0010*x^2.0478

Observations:
1. The power model represents relationships where Y depends on X raised to a constant power.
2. The graph shows an increasing nonlinear relationship.
3. The exponent 2.0478 indicates that Y increases approximately with the square of X.
4. The coefficient 2.0010 represents the scaling factor.
5. The R² value of 0.9831 indicates that the model explains approximately 98.31% of the variation in the data.
6. The fitted curve follows the generated data points closely.
7. The high R² value indicates that the power model provides a very good fit.
Effect of varying parameters
- Increasing the exponent (b): The curve becomes steeper for X values greater than 1.
- Decreasing the exponent (b): The curve grows more slowly for X values greater than 1.
- Increasing the coefficient (a): The curve scales upwards.
- Decreasing the coefficient (a): The curve scales downwards.
- Increasing random noise: The data points become more scattered, generally reducing the accuracy of the fit.

## **Visualization – Comparison of Curve Fitting Models**
GRAPH OBSERVATIONS
1. Linear Fit: The red straight line represents the linear regression model, while the blue points represent the original data. The points show considerable scattering around the fitted line.
2. Quadratic Fit: The red parabolic curve follows the blue data points closely, showing a strong nonlinear relationship.
3. Exponential Fit: The curve rises rapidly as X increases, representing exponential growth.
4. Power Fit: The curve shows an increasing nonlinear relationship, where Y changes according to a power of X.
5. Each graph displays its corresponding R² value in the title, helping evaluate how well the fitted model represents its dataset.
6. The red curves represent predicted values, while the blue points represent the original generated data.

Effect of varying parameters
- Increasing random noise makes the data points more scattered and generally reduces R².
- Decreasing random noise makes the fitted curve follow the data more closely.
- Increasing the number of data points can provide a more detailed representation of the underlying relationship.
- Changing the mathematical coefficients alters the slope, curvature, growth rate or position of the fitted model.

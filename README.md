# Linear Regression From Scratch (Pure Python & NumPy)

I wanted to truly understand how machine learning works under the hood, so I decided to build a Linear Regression model from scratch. No Scikit-Learn, no advanced ML libraries.

## The Journey So Far (Grade 9 Milestone)
I recently finished learning Linear Alegbra, and I wanted to see how those concepts apply to real-world code. To test this, I used a simple dataset predicting house prices based on square footage.

Because I haven't taken Calculus yet, I didn't want to just blindly copy-paste a Gradient Descent Formula I didn't understand. Instead, I challenged myself to optimize the model using pure logic:
* **The Equation:** y = wX + b; prediction = weight * input + bias
* **The Loss Function:** Mean Squared Error (MSE)
* **The Optimization** An `if/else` "Hill Climbing" loop that tweaks the weight and bias, tests the error, and dynamically adjusts direction based on whether the MSE imrpoves.

**Current Result:** The algorithm successfully optimized the parameters down to a mathematical floor of **MSE = 25** (which is the limit for this noisy dataset !). It correctly found the underlying line trend entirely through logical brute-force.

----- 

## What's Next ? ( The Calculus Roadmap )
While the `if/else` guessing engine works perfectly for one variable, I know it doesn't scale efficiently when we add more feeatures (like bedrooms, location, etc...), and it tales thousands of iterations to coverge.

**My next immediate goals are:**
1. Dive into **Calculus** this week to master derivatives and rates of change.
2. Replace the bulky `if/else` loops with a clean, vectorized **Gradient Descent** implementation.
3. Scale with matrix dimensions to handle multiple input features efficiently.

*Built entirely in LazyVim and Jupyter Lab*

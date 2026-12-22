# Reinforcement Learning-Based Competitive Pricing Optimization

## Project Overview

This project focuses on optimizing delivery fee strategies for two competing food delivery platforms using Reinforcement Learning.

Two hypothetical platforms, **FoodFast** and **QuickBite**, compete in a simulated market. Both platforms independently select delivery fees to attract customers and maximize their profits.

The project implements the **Q-Learning algorithm** to learn effective pricing strategies through repeated interactions with the simulated market environment.

## Objectives

- Create two competing food delivery platforms.
- Define different delivery fee strategies.
- Develop a customer demand model based on delivery fees.
- Simulate customer demand, revenue, and profit.
- Implement Q-Learning for pricing optimization.
- Compare the performance of both platforms.
- Identify the most profitable pricing strategies.

## Technologies Used

- Python
- Visual Studio Code (VS Code)
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Random Module

## Platforms

| Platform | Description |
|---|---|
| FoodFast | Platform A |
| QuickBite | Platform B |

Both platforms independently select delivery fees and compete to attract customers in the simulated market.

## Simulation Parameters

| Parameter | Value |
|---|---|
| Total Customers | 100 |
| Cost Per Order | 15 |
| Available Delivery Fees | 10, 20, 30, 40, 50 |
| Training Episodes | 1000 |
| Learning Rate | 0.1 |
| Discount Factor | 0.9 |
| Initial Exploration Rate | 0.2 |

*Note: All values are illustrative and used for simulation purposes.*

## Methodology

### 1. Business Environment Setup

Two hypothetical food delivery platforms, FoodFast and QuickBite, are created to simulate a competitive pricing environment.

### 2. Delivery Fee Selection

Both platforms select delivery fees independently from five available options:

- ₹10
- ₹20
- ₹30
- ₹40
- ₹50

### 3. Customer Demand Model

Customer demand is calculated based on the delivery fees selected by both platforms.

The platform's customer demand is determined using the following formula:

**FoodFast Demand:**

Demand A = Total Customers × (QuickBite Fee / (FoodFast Fee + QuickBite Fee))

**QuickBite Demand:**

Demand B = Total Customers × (FoodFast Fee / (FoodFast Fee + QuickBite Fee))

### 4. Revenue and Profit Calculation

Revenue and profit are calculated based on delivery fees and customer demand.

**Revenue Formula:**

Revenue = Customer Demand × Delivery Fee

**Profit Formula:**

Profit = Customer Demand × (Delivery Fee − Cost Per Order)

### 5. Q-Learning Implementation

The Q-Learning algorithm helps both platforms learn suitable delivery fee strategies through repeated interactions.

Each platform maintains an independent Q-table.

The learning process includes:

- Initializing Q-tables.
- Exploring different delivery fee options.
- Selecting actions using an epsilon-greedy strategy.
- Calculating rewards based on profit.
- Updating Q-values using the learning rate and discount factor.
- Reducing the exploration rate gradually.
- Training both platforms for 1000 episodes.

### 6. Performance Evaluation

The performance of both platforms is evaluated using:

- Average profit comparison.
- Delivery fee selection distribution.
- Average customer demand.
- Customer demand share.
- Final recommended delivery fee.
- Updated Q-table values.

## Visualizations

The project uses Matplotlib to generate the following visualizations:

**1. Delivery Fee Selection Distribution**

A grouped bar chart comparing the number of times each delivery fee is selected by FoodFast and QuickBite.

**2. Average Profit Comparison**

A bar chart comparing the average profits of both platforms.

**3. Average Customer Demand Share**

A pie chart displaying the percentage of customer demand attracted by each platform.

## Project Workflow

1. Import the required Python libraries.
2. Create two competing food delivery platforms.
3. Define available delivery fee options.
4. Set simulation parameters.
5. Develop the customer demand function.
6. Calculate revenue and profit.
7. Initialize independent Q-tables.
8. Configure Q-Learning parameters.
9. Implement the epsilon-greedy strategy.
10. Train both platforms for 1000 episodes.
11. Update Q-table values.
12. Calculate average profits and customer demand.
13. Generate performance visualizations.
14. Identify the final recommended pricing strategies.

## Expected Outcome

The project demonstrates how Reinforcement Learning can be applied to competitive pricing optimization.

Through repeated interactions with the simulated market, both platforms learn delivery fee strategies.

The results help compare:

- Profitability of both platforms.
- Customer demand distribution.
- Delivery fee selection patterns.
- Learned pricing strategies.

## Future Enhancements

- Introduce additional competing food delivery platforms.
- Include more customer demand factors.
- Implement advanced Reinforcement Learning algorithms.
- Use real-world food delivery datasets.
- Develop an interactive dashboard for pricing analysis.


## Conclusion

This project demonstrates the application of Q-Learning in a competitive food delivery pricing environment.

FoodFast and QuickBite independently select delivery fees and receive rewards based on their calculated profits.

The simulation evaluates their performance through Q-table updates, average profit comparison, delivery fee distribution, and customer demand analysis.

Overall, the project highlights how Reinforcement Learning can support intelligent pricing decisions and profit optimization in a competitive market.


---

**Project Domain:** Machine Learning – Reinforcement Learning

**Algorithm:** Q-Learning

**Application:** Competitive Pricing Optimization

---

AUTHOR

Madhumitha U

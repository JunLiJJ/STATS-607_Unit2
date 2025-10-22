### Aims
比较三种估计器（Outcome Regression, IPW, Doubly Robust）在模型正确与误指定情形下的偏差与方差表现。

### Data-generating mechanism
X ~ N(0, 1)  
A ~ Bernoulli(logit⁻¹(0.4 + 0.6X))  
Y = 1 + 2A + 0.5X + ε, ε ~ N(0, 1)

三种场景：
1. 两模型均正确  
2. Outcome Regression 误指定  
3. Propensity Model 误指定

### Estimands
平均处理效应 (ATE) = E[Y(1) − Y(0)] = 2

### Methods
- Outcome Regression (OLS)  
- Inverse Probability Weighting (Logit)  
- Doubly Robust (两者结合)

### Performance measures
Bias, Variance, MSE, Coverage (95% CI)

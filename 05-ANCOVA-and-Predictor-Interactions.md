## ANCOVA ##
ANCOVA (Analysis of Covariance) blends ANOVA and regression. It's used to compare means of a dependent variable across different groups (categorical independent variable/factor) while statistically controlling for the influence of one or more continuous variables (covariates). This control helps to reduce error variance and increase the power of the test for group differences.  Please note covariates sometimes arev refer as explanatory variables, features and predictors.

### Basic ANCOVA (No Interaction) ###

**Model:**

For illustration purpose , the model below describe a ANCOVA model of a treatment group of 2 levels and 1 continuous covariate variable.  (The model can be extend with more treatment group level and additional covariates.) 

$$
\begin{alignat*}{4}
&&y_i &= \beta_0 + \beta_1 z_{i} + \beta_2 x_{i} + \epsilon_i && \\
&&\text{where}    &\text{$y_i$ is the response variable for the $i$ -th observation} && \\
&&    &\text{$z_{i}$ is the indicator (dummy) variables for the non-base group similar to ANOVA} && \\
&&    &\text{$x_{i}$ ist the continuous (covariates) variables that influence the response} && \\
&&    &\text{$\epsilon_i$ is assumed to be randomness of observation and is normally distributed i.e. $\epsilon_i \sim N(0,\sigma^2)$}  && \\
&&    &\text{$\beta_0$ is the mean response for the baseline group controlling (holding constant value) the covariate $x_i$}  && \\
&&    &\text{$\beta_1$ is the adjusted difference in the mean response between the non-base group and the base group controlling (holding } && \\
&&    &\text{constant value) the covariate $x_i$} && \\
&&    &\text{$\beta_2$ is the change in mean response for a one-unit increase in the covariate $x_i$, holding the treatment group constant} && \\
\end{alignat*}
$$

**Interaction**

If the differences across groups depend on the values of the continuous covariate, it is call **Interaction**.  Example: Regular exercise (doing regular exercise or not) improves productivity, but the effect is stronger for well-rested individuals (hours slept covariate).

The basic ANCOVA model assume there is no **interaction** between treatment group and the covariate.  The relationship between the covariate $x$ and the response variable $y$ is the same for both treatment groups (the base group and the non-base group). In other words, the lines representing the relationship between $x$ and $y$ for each group has the same slope $\beta_2$ therefore they are parallel.


### ANCOVA with Interaction ###

**Model:**

To check if there is **Interaction** effect, we could add an interaction term ($z_i x_i$) to the basic ANCOVA model as follow:

$$
\begin{alignat*}{4}
&&y_i &= \beta_0 + \beta_1 z_{i} + \beta_2 x_{i} + \beta_3 z_{i}x_{i}+\epsilon_i && \\
\end{alignat*}
$$

Note If $z_i=0$, (treatment at base level):

$$
\begin{alignat*}{4}
&&y_i &= \beta_0 + \beta_2 x_{i} + \epsilon_i && \\
\end{alignat*}
$$

Note If $z_i=1$, (treatment at level 1):

$$
\begin{alignat*}{4}
&&y_i &= \beta_0 + \beta_1 + \beta_3 x_{i} + \beta_4 x_{i} + \epsilon_i && \\
&&      &= (\beta_0 + \beta_1) + (\beta_3 + \beta_4) x_{i} && \\
\end{alignat*}
$$

If we plot the regression line of $z_i=0$ and $z_i=1$ respectively, they will have a different intercept and slope.

#### Significance of Interaction Term in ANCOVA ####

To determine the if interaction term is needed to added to an ANCOVA model, we can perform a (partial F-test)[https://github.com/chanchishing/Linear-Regression/wiki/03-Hypothesis-Tests-of-Least-Square-Parameter-and-Model#partial-f-test-for-regression-model] on the simpler model of ANCOVA w/o interaction against the more complex ANCOVA with Interaction model.  If there is a large F-statistics and smaller p-value of the F-test, we can conclude the more complicated ANCOVA with Interaction model is needed.




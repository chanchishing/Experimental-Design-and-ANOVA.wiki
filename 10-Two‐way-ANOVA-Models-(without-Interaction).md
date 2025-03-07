### Two-way Anova ###

Two-way ANOVA study the influence of two independent variables (factors) on a single dependent variable. It assesses:

1. **Main effects**: The individual impact of each independent variable (factor) on the dependent variable.
2. **Interaction effect**: Whether the combined effect of the two facgtors on the dependent variable is significant, i.e., if the effect of one factor depends on the level of the other factor.

Two-way ANOVA is useful in experiments with two categorical independent variables and a continuous dependent variable, and like one-way ANOVA, it assumes normality, homogeneity of variances, and independence of observations.

Some terms often used in Two-way ANOVA:

***Replication***, is the repeated observation under the same combination of factor.

***Full Factorial Design*** is a study that includes all possible combination of the levels of the factors at least once.

A two-say ANOVA is ***Balanced***, if each factor level combination contains the same number of replications.

### Two-way ANOVA model ###

Suppose that we have a reponsible variable $y$ that has two factors; the first factor $\tau_j$ is a fractor at $j=1,\cdots,J$ levels and another factor $\alpha_k$ at $k=1,\cdots,K$ levels.  we can model the Two-way ANOVA in in two equivalent ways ***The Mean Model*** and **The Effect Model**. 

### 1. The Mean Model ###

The Mean Model tells you something about each measurement being described as a random deviation from the mean value of intersecting groups:

$$
\begin{alignat*}{4}
&& y_{ijk} &= \mu_{jk} + \epsilon_{ijk} && \\
&&         &\text{where } && \\
&&         &\text{$y_{ijk}$ is the i-th measurement of the data of $y$ for $j$-th group of $\tau$ and $k$-th group of $\alpha$}  && \\
&&         &\text{$\mu_{jk}$ is the population mean of $y$ for the group $j$ intersecting $k$} && \\
&&         &\text{$\epsilon_{ijk}$ is the error term and it is idd normally distributed with a constant variance i.e. $\epsilon_{ijk} \overset{\text{iid}}\sim N(0,\sigma^2)$}  && \\
\end{alignat*}
$$

### 2. The Effect Model ###

Assuming there is no interaction between $\tau$ and $\alpha$, the Effect Model said each measurement can be described as a combination of systematic deviations from a grand mean, $\mu$. Some of those deviations will be due to the factor $\tau$ and others due to the factor $\alpha$ and a random deviation from each one of the effects.

$$
\begin{alignat*}{4}
&& y_{ijk} &= \mu + \tau_j + \alpha_k + \epsilon_{ijk} && \\
&&         &\text{where } && \\
&&         &\text{$\mu$ is the grand mean, it is the mean across all measurement regardless of grouping} && \\
&&         &\text{$\tau_j$ is the true difference between $\mu$ and the mean of the response in the $j$-th level of the $\tau$ factor, holding $\alpha$ constant}  && \\
&&         &\text{$\alpha_k$ is the true difference between $\mu$ and the mean of the response in the $k$-th level of the $\alpha$ factor, holding $\tau$ constant}  && \\
&&         &\text{$\epsilon_{ijk}$ is the error term and it is idd normally distributed with a constant variance i.e. $\epsilon_{ijk} \overset{\text{iid}}\sim N(0,\sigma^2)$} && \\
&&         &\text{Also note we need: $\sum \tau_j = \sum \alpha_k=0$ ;otherwise the model will be non-identifiable} && \\
\end{alignat*}
$$

Without the constraint $\sum \tau_j = \sum \alpha_k=0$, we could redefine $\mu$ and the $\tau_j$ (or $\alpha_k$) in infinitely many ways while keeping the model predictions the same, making it impossible to uniquely estimate the parameters (identifiable).


### Two-way ANOVA as a Regression Model ###

Let's illustrate Two-way ANOVA as a Regression Model using an example.  Suppose we have one factor, $\tau$, with $3$ levels $\\{ 1,2,3\\}$ and another factor, $\alpha$ has $2$ levels $\\{ 1,2\\}$.  The regression form of this model is 

$$
\begin{alignat*}{4}
&& Y_i &= \beta_0 + \beta_1\tau_{i,2} + \beta_2\tau_{i,3} +\beta_3\alpha_{i,2} + \epsilon_i && \\
&&     &\text{Note} && \\
&&     &\text{$\tau$ and $\alpha$ are indicator variables of the two factors} && \\
&&     &\text{The second subscript of indicator variables is the respective level of the factor}  && \\
&&     &\text{The second subscript start at 2 for similar reason of one-way ANOVA, where} && \\
&&     &\text{index $1$ is reserve of the 'base' level of comparison and is omitted in the model}  && \\
&&     &\text{to avoid singular (no inverse) Hat Matrix in looking of "Least Square" solutions of $\beta$'s} && \\
&&     &\text{$\epsilon_{ijk}$ is the error term and it is idd normally distributed with a constant variance i.e. $\epsilon_{ijk} \overset{\text{iid}}\sim N(0,\sigma^2)$} && \\
\end{alignat*}
$$

Interpretation of model parameters:

<table>
    <tr>
        <th class="header" rowspan="2"></th>
        <th class="header" colspan="3">Factor τ</th>
    </tr>
    <tr>
        <th>τ=Level 1</sub></th>
        <th>τ=Level 2</sub></th>
        <th>τ=Level 3</sub></th>
    </tr>
    <tr>
        <th class="header">α=Level 1</th>
        <th>μ<sub>1,1</sub> = (β<sub>0</sub>)</th>
        <th>μ<sub>2,1</sub> = (β<sub>0</sub>) + β<sub>1</sub></th>
        <th>μ<sub>3,1</sub> = (β<sub>0</sub>) + β<sub>2</sub></th>
    </tr>
    <tr>
        <th class="header">α=Level 2</th>
        <th>μ<sub>1,2</sub> = (β<sub>0</sub> + β<sub>3</sub>)</th>
        <th>μ<sub>2,2</sub> = (β<sub>0</sub> + β<sub>3</sub>) + β<sub>1</sub></th>
        <th>μ<sub>3,2</sub> = (β<sub>0</sub> + β<sub>3</sub>) + β<sub>2</sub></th>
    </tr>
</table>

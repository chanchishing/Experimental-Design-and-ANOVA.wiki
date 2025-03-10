### Effect Model of Two-way ANOVA with Interaction ###

The [Effect Model of Two-way AMOVA (w/o Interaction)](https://github.com/chanchishing/Experimental-Design-and-ANOVA/wiki/10-Two%E2%80%90way-ANOVA-Models-(without-Interaction)#2-the-effect-model) can be modified to model Two-way ANOVA with Interaction by adding an Interaction Term, $(\tau\alpha)\_{jk}$:

$$
\begin{alignat*}{4}
&& y_{ijk} &= \mu + \tau_j + \alpha_k  + (\tau\alpha)\_{jk} +\epsilon_{ijk} && \\
&&         &\text{where } && \\
&&         &\text{- $\mu$ is the grand mean, it is the mean across all measurement regardless of grouping} && \\
&&         &\text{- $\tau_j$ is the true difference between $\mu$ and the mean of the response in the $j$-th level of the $\tau$ factor, holding $\alpha$ constant}  && \\
&&         &\text{- $\alpha_k$ is the true difference between $\mu$ and the mean of the response in the $k$-th level of the $\alpha$ factor, holding $\tau$ constant}  && \\
&&         &\text{$(\tau\alpha)\_{jk}$ is the interactive term. It is the true difference between the mean response at the combination of the $j$-th } && \\
&&         &\text{level of $\tau$ and the $k$-th level of $\alpha$, and the mean response that would be predicted by the additive effects} && \\
&&         &\text{of $\tau_j$ and $\alpha_k$ alone (i.e., without interaction). Note $(\tau\alpha)\_{jk}$ here does not mean $\tau$ multiply $\alpha$, $(\tau\alpha)\_{jk}$ is a single term} && \\
&&         &\text{- $\epsilon_{ijk}$ is the error term and it is idd normally distributed with a constant variance i.e. $\epsilon_{ijk} \overset{\text{iid}}\sim N(0,\sigma^2)$} && \\
&&         &\text{- Also note we need: $\sum \tau_j = \sum \alpha_k=0$ ;otherwise the model will be non-identifiable} && \\
\end{alignat*}
$$

### Regression Model of Two-way ANOVA with Interaction ###

Let's illustrate Two-way ANOVA with Interaction as a Regression Model using an example.  Suppose we have one factor, $\tau$, with $3$ levels $\\{ 1,2,3\\}$ and another factor, $\alpha$ has $2$ levels $\\{ 1,2\\}$.  The regression form of this model with Interaction is 

$$
\begin{alignat*}{4}
&& Y_i &= \beta_0 + \beta_1\tau_{i,2} + \beta_2\tau_{i,3} +\beta_3\alpha_{i,2} + \beta_4\tau_{i,2}\alpha_{i,2}  + \beta_5\tau_{i,3}\alpha_{i,2} +\epsilon_i && \\
&&     &\text{Note} && \\
&&     &\text{$\tau$ and $\alpha$ are indicator variables of the two factors} && \\
&&     &\text{The second subscript of indicator variables is the respective level of the factor}  && \\
&&     &\text{The second subscript start at 2 for similar reason of one-way ANOVA, where} && \\
&&     &\text{index $1$ is reserve of the 'base' level of comparison and is omitted in the model}  && \\
&&     &\text{to avoid singular (no inverse) Hat Matrix in looking of "Least Square" solutions of $\beta$'s} && \\
&&     &\text{$\epsilon_{ijk}$ is the error term and it is idd normally distributed with a constant variance i.e. $\epsilon_{ijk} \overset{\text{iid}}\sim N(0,\sigma^2)$} && \\
\end{alignat*}
$$

Suppose the indicator variable $\tau_{i,2}$ and $\alpha_{i,2}$ are $1$, $\tau_{i,2}\alpha_{i,2}$ will also be $1$; and $\tau_{i,3}$ will be $0$. Then we will have:

$$
\begin{alignat*}{4}
&& Y_i &= \beta_0 + \beta_1 + \beta_3 + \beta_4 + \epsilon_i && \\
&&     &\text{we can interpret $\beta_4$ as the additional effect when level 2 of $\tau$ and level 2 of $\alpha$ are both in effect } && \\
&&     &\text{on $Y_i$ in addition to just level 2 of $\tau$ and level 2 of $\alpha$ is in effect.} && \\
\end{alignat*}
$$

Further on the above, the interpretation of the model parameters of our example is summarized in the below table:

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
        <th>μ<sub>2,2</sub> = (β<sub>0</sub> + β<sub>3</sub>) + β<sub>1</sub> + β<sub>4</sub> </th>
        <th>μ<sub>3,2</sub> = (β<sub>0</sub> + β<sub>3</sub>) + β<sub>2</sub> + β<sub>5</sub> </th>
    </tr>
</table>

### F-test for Interactions ###

We can test if there is interaction by conducting [Partial F-test](https://github.com/chanchishing/Linear-Regression/wiki/03-Hypothesis-Tests-of-Least-Square-Parameter-and-Model#partial-f-test-for-regression-model) on the Regression Model without Interaction against the Regression Model with Interaction:  

$$
\begin{alignat*}{4}
&& ~~~~H_0 :& \text{There is no interaction. .i.e. the reduced model} && \\
&&     & Y_i = \beta_0 + \beta_1\tau_{i,2} + \beta_2\tau_{i,3} +\beta_3\alpha_{i,2} +\epsilon_i \\
&&     & && \\
&& \text{vs  } H_1 :& \text{There is interaction i.e. the full model} && \\
&&     & Y_i = \beta_0 + \beta_1\tau_{i,2} + \beta_2\tau_{i,3} +\beta_3\alpha_{i,2} + \beta_4\tau_{i,2}\alpha_{i,2}  + \beta_5\tau_{i,3}\alpha_{i,2} +\epsilon_i &&  \\
\end{alignat*}
$$

If the p-value of the F-test is below a pre-defined significant level, then we have evidence to reject the null hypothesis and conclude there is evidence that there is interaction.  

## Randomized Complete Block Design ##

The core idea behind Randomized Complete Block Design (RCBD) are: 

1.  **Complete:**  The "complete" part of the name means that *every* treatment is present in *every* block.  This is the fundamental structure.

2.  **Randomized:** Within each block, the treatments are assigned *randomly* to the experimental units.  This randomization helps control for unknown or uncontrollable sources of variation within the block.

3.  **One Experiment Unit is assigned to one treatment-block pair:** The core assumption and design principle is that you have one experimental unit for each unique combination of a block and a treatment.  This allows you to isolate the treatment effect by controlling for the block effect. The ANOVA table is created with this assumption.

Note: Because there's only one observation per block-treatment combination, any variation within that combination is indistinguishable from random error. The interaction effect is completely confounded with the error term. We cannot separate the true interaction effect from random noise. Mathematically, the interaction effect and the error term become the same thing in the calculations.

The key feature to a **Randomized Complete Block Design (RCBD)** is the notion of blocking. Blocking is a technique used to indicate other factors in our experiment, which contribute to undesirable variation and sometime blocking variables are called **nuisance variables**, and blocking techniques can be used in experimental designs to control sources of variation. 

In a RCBD, units are first divided into homogeneous blocks before they are randomly assigned to a treatment group.

In Design of Experiment, the general rule to decide Block or Randomize is, "Block what you can control; Randomize what you cannot".  The below table illustrate this idea.

|  Nuisance Variable  |   Known | Unknown |
|---------------------|---------|---------|
| Controllable        | Block Design |  - |
| Uncontrollable      | ANCOVA       | Completely Randomized Design|

- Controllable here means the experimenter is able to measure and assign different levels of  the Nuissance Variabe to experiment units; 

- Uncontrollable means the experimenter is unable to assign the Nuisance Variable to experiment units but just able to measure its level, so it is impossible to do Blocking in the experiment.  

- Unknown Nuisance Variable means the experimenter does not know if there exists Nusiance viraiable or not, so the only option is to use Completely Radomized Design CRD.

### Model of Randomized Complete Block Design ###

We can model a RCBD with 1 treatment factor and 1 blocking factor using 2-Way ANOVA model.  Let $\tau$ be the treatment factor with $J$ levels and $\alpha$ be the block factor with $K$ levels. Randomization is within the blocks. 

$$
\begin{alignat*}{4}
&& y_{ijk} &= \mu + \tau_j + \alpha_k +\epsilon_{ijk} && \\
&&         &\text{where } && \\
&&         &\text{- $\mu$ is the grand mean, it is the mean across all measurement regardless of grouping} && \\
&&         &\text{- $\tau_j$ is the true difference between $\mu$ and the mean of the response in the $j$-th level of the $\tau$ factor, holding $\alpha$ constant}  && \\
&&         &\text{- $\alpha_k$ is the true difference between $\mu$ and the mean of the response in the $k$-th level of the $\alpha$ factor, holding $\tau$ constant}  && \\
&&         &\text{- $\epsilon_{ijk}$ is the error term and it is idd normally distributed with a constant variance i.e. $\epsilon_{ijk} \overset{\text{iid}}\sim N(0,\sigma^2)$} && \\
\end{alignat*}
$$

### Hypothesis test of Randomized Complete Block Design ###

With the RCBD model above we can test a RCBD the followings:

1. Neither the blocking factor nor the treatment factor is statistically significant using F-test to compare the regression model of $H_0$ and $H_1$ below:

$$
\begin{alignat*}{4}
&& H_0 :& Y_{ijk} = \mu + \epsilon_{ijk} && \text{both $\tau$ (treatment factor) and $\alpha$ (block factor) has no effect on $Y$} \\
&& vs & && \\
&& H_1 :& Y_{ijk} = \mu + \alpha_k+\epsilon_{ijk} && \text{only $\alpha$ (block factor) has effect on $Y$} \\
\end{alignat*}
$$

2. The treatment factor is statistically significant given the blocking factor using F-test  to compare the regression model of $H_0$ and $H_1$ below:

$$
\begin{alignat*}{4}
&& H_0 :& Y_{ijk} = \mu + \alpha_k+\epsilon_{ijk} && \text{$\alpha$'s (block factor) effect on $Y$} \\
&& vs& && \\
&& H_1 :& Y_{ijk} = \mu + \tau_j+ \alpha_k+\epsilon_{ijk} && \text{$\tau$ (treatment factor) has effect with $\alpha$ (block factor) on $Y$}  \\
\end{alignat*}
$$

The below ANOVA Table summarizes the partitioning of the total variance of a RCBD.

|ANOVA Table |df|Sum of Squares|MS (Mean Square)|F Stat|p-value|
|-|--|--------------|---|------|-------|
|Block| $K-1$| $SS_{block}$| $MS_{block}=\dfrac{SS_{block}}{(K-1)}$ | $\dfrac{MS_{block}}{MSE}$|p-value for F-test on blocks|
|Treatment| $J-1$| $SS_{treat}$| $MS_{treat}=\dfrac{SS_{treat}}{(J-1)}$ | $\dfrac{MS_{treat}}{MSE}$|p-value for F-test on treatment|
|Residuals| $(K-1)(J-1)$| $SS_{resid}$| $MSE=\dfrac{SS_{resid}}{(K-1)(J-1)}$ | | |
|Total| $(JK-1)$| $SS_{total}$| | | |

Also note that 

$$
\begin{alignat*}{4}
&& SS_{Total} &= SS_{block} + SS_{treat} + SS_{resid}&&  \\
&& &\text{where} &&  \\
&& & \text{- $SS_{block}$ is the Sum of squares due to blocks (variability between blocks)} &&  \\
&& & \text{- $SS_{treat}$ is the Sum of squares due to treatments (different levels of the factor being studied)} &&  \\
&& & \text{- $SS_{resid}$ is the Residual sum of squares (variation within the treatments and blocks not explained} && \\
&& & \text{by the treatments or blocks)} &&  \\
\end{alignat*}
$$


The ratio MS_block/MSE follows an F-distribution because, under the null hypothesis of no block effects and the assumptions of ANOVA, both the numerator and denominator are independent estimates of the same population variance, scaled by chi-square distributions. The F-test then assesses whether the observed ratio is significantly larger than what would be expected by chance if the null hypothesis were true. If the F-statistic is large, it suggests that the block effects are real and not just due to random variation.

## Randomized Complete Block Design ##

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

### Model Randomized Complete Block Design ###

We can model a RCBD with 1 treatment factor and 1 blocking factor using 2-Way ANOVA model.  Let $\tau$ be the treatment factor with $J$ levels and $\alpha$ be the block factor with $K$ levels.  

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


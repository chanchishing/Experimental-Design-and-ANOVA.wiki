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

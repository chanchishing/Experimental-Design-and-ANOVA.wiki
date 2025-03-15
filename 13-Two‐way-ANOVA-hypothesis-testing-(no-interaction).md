## Two-way ANOVA hypothesis testing (no interaction) ##

We can conduct [planned comparisons](https://github.com/chanchishing/Experimental-Design-and-ANOVA/wiki/07-Planned-Comparisions) of two-way ANOVA on
- marginal effects (change a factor to another level, holding the other factor constant)
- combined effects (does different combination of factors affect the mean of the response)

For Planned Comparison test for Two-way ANOVA being meaningful it also needed to satisfy the same [criteria of Planned Comparison test for One-way ANOVA](https://github.com/chanchishing/Experimental-Design-and-ANOVA/wiki/07-Planned-Comparisions#criteria-for-planned-comparisons-in-anova)
 
### Example ####

Suppose we want to test if there is any difference between the means of 2nd level and 1st level of the 1st factor holding the 2nd factor constant :

$$
\begin{alignat*}{4}
&& H_o &: \mu_{2.} - \mu_{1.} && \\
&&     &\text{where} && \\
&&     &\text{$\mu_{2.}$ is the mean of level $2$ of factor $1$ holding factor $2$ constant} && \\
&&     &\text{$\mu_{1.}$ is the mean of level $1$ of factor $1$ holding factor $2$ constant} && \\
&&     &\text{note the $.$ in $\mu_{2.}$ and $\mu_{1.}$ reminding us the factor $2$ is holding constant} && \\
\end{alignat*}
$$

Form previous [lessons](https://github.com/chanchishing/Experimental-Design-and-ANOVA/wiki/07-Planned-Comparisions#example) ,the contrast, $\gamma$, of this example will be:

$$
\begin{alignat*}{4}
&& \gamma &= \mu_{2.} - \mu_{1.} && \\
\end{alignat*}
$$

And the estimate of the contrast, $\widehat{\gamma}$ will be:

$$
\begin{alignat*}{4}
&& \widehat{\gamma} &= \overline{Y_{2.}} - \overline{Y_{1.}} && \\
&&     &\text{where} && \\
&&     &\text{$\overline{Y_{2.}}$ is the sample mean of level $2$ of factor $1$} && \\
&&     &\text{$\overline{Y_{2.}}$ is the sample mean of level $1$ of factor $1$} && \\
\end{alignat*}
$$

The distribution of $\widehat{\gamma}$ is:

$$
\begin{alignat*}{4}
&& \widehat{\gamma} & \overset{H_0}{\sim}~N(\mu_\gamma=\gamma,\sigma_\gamma^2) && \\
\end{alignat*}
$$

Since we don't know $\sigma_\gamma^2$, we estimate it by $\widehat{\sigma_\gamma^2}$, then we will have a t-drisribution:

$$
\begin{alignat*}{4}
&& \widehat{\gamma} & \overset{H_0}{\sim}~N(\mu_\gamma=\gamma,\sigma_\gamma^2) && \\
&& \widehat{\gamma} & \overset{H_0}{\sim}~t_{n-J}(\gamma,\widehat{\sigma^2_\gamma}) && \\
\end{alignat*}
$$

There is ```R``` functions conveniently help to do this kind of t-test without the need to do code all the 'boilerplate' code of finding sample means and variance from scratch.  Below is an examplue using the ```lsmeans``` package (note ```lsmeans``` is replaced by ```emmeans``` but it works in similar manner) 

```
library(lsmeans)


# We fitted a two-way ANOVA model with treatment and cycle as the factors and stored the
# linear model in twoway
# We want to do a PALNNED Test for a pair of treatment level to see if they are different
twoway = lm(score~treatment+cycle,df=example)  

# Do the pairwise t-test holding the cycle factor constant, 
#  - pairs() will output all the pairwise t-test for levels of treatment,
#  - Note the adjust parameter is set to none, NO FAMIYWISE ADJUSTMENT IS MADE HERE
#    we can ONLY make reference to the p-value for the pair of treatment level we want to
#    do test, p-value output of other pairs SHOULD BE IGNORED
pairs(lsmeans(twoway),cycle),adjust=none)

# If we want to do Post-hoc comparison, we can make use of the adjust parameter of pairs()
# For the example below, the adjust parameter set set to bonferroni, meaning the p-value
# output is adjusted using the Bonferroni method
# We can use the p-value output to compare difference of among all the treatment levels as
# it has been adjusted
pairs(lsmeans(twoway),cycle),adjust=bonferroni)
```
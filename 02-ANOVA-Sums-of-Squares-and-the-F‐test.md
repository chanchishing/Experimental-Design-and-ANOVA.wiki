### ANOVA ###

**ANOVA** help to answer the question of "Are there differences with respect to the mean of a continuous response variable across different groups or across different levels of a factor?"



### ANOVA F-test ###

It can be shown that the ratio of $SS_{treat}$, $SS_{resid}$ with their respective degrees of freedom, follows the F-distribution. 

$$
\begin{alignat*}{4}
&&F &= \dfrac{\dfrac{SS_{treat}}{(J-1)}}{\dfrac{SS_{resid}}{(n-J)}} \sim F_{(J-1,n-J)} &&\\
&& &\text{where $J$ is the number of groups and $n$} &&\\
&& &\text{is the total number of observations of all groups} &&\\
\end{alignat*}
$$ 

When F is large it means the variability of mean between group is much bigger than the variability within group, therefore this give us a reason to believe the difference mean between group is due to the grouping rather than randomness in sampling.

Put it to hypothesis testing, we can let:

$$
\begin{alignat*}{4}
&& H_0 &: \text{There is no difference across groups} && vs\\
&& H_1 &: \text{There are some differences across groups} &&\\
\end{alignat*}
$$ 

If our sample have a $F$ value large enough to give a p-value smaller than our predefined significant level $\alpha$ (usually= $0.05$ ), we have significant statistical evidence to reject $H_0$ to accept $H_1$.

**Note:** the ANOVA F-test only tell yes/no whether there is difference in group, it does not infer the magnitude of difference. A large $F$ or a small p-value does not imply a big (or small) difference in the mean and also does not indicate which group(s) is/are different from other group(s) in the study. 
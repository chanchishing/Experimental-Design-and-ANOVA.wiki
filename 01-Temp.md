**ANOVA (Analysis of Variance)** is a statistical method used to compare the means of two or more groups to determine if there are statistically significant differences between them. It try to tell if it is statistically significant that the difference between observed group means is due to randomness in **sampling** or not.




- Mean of a group j in ANOVA, $~\overline{Y_{.j}}$ is: 

$$
\begin{alignat*}{4}
&&\overline{Y_{.j}} &= \frac{1}{n_j} \sum_{i=1}^{n_j} Y_{ij} &&\\
&& &\text{where $Y_{ij}$ is the $i$-th observation in group $j$ and $n_j$ is the number of observations in group $j$}
\end{alignat*}
$$

- Grand mean, $~\overline{Y_{..}}$ is the overall mean of all the observations across all groups and can be calculated based on all the group means:

$$
\begin{alignat*}{4}
&&\overline{Y_{..}} &= \frac{1}{J} \sum_{j=1}^{J} \overline{Y_{.j}} &&\\
&& &\text{where $J$ is the number of groups in the ANOVA study}
\end{alignat*}
$$

- Total Sums of Squares ($TSS$) measures the total variability of data units:

$$
\begin{alignat*}{4}
&&TSS &=  \sum_{j=1}^{J} \sum_{i=1}^{n_j} (Y_{ij}-\overline{Y_{..}})^2 &&\\
&& &\text{It is the sum of the square of the difference between each response to the grand mean}
\end{alignat*}
$$

- Treatment Sums of Squares ($SS_{treat}$) measures the variability between group:

$$
\begin{alignat*}{4}
&&SS_{treat} &=  \sum_{j=1}^{J} (\overline{Y_{.j}}-\overline{Y_{..}})^2 &&\\
&& &\text{It is the sum of the square of the difference between group mean of response and grand mean of response.} &&\\
&& &\text{$SS_{treat}$ should be small if treatment group has no (or little) effect on the response variable.} &&\\
\end{alignat*}
$$

- Residue Sums of Squares ($SS_{resid}$) of a group measures the variability within a particular group:

$$
\begin{alignat*}{4}
&&SS_{resid} &=  \sum_{i=1}^{n_j} (Y_{ij}-\overline{Y_{.j}})^2 &&\\
&& &\text{For a fixed $j$, $SS_{resid}$ is the sum of the square of the difference} &&\\
&& &\text{between response of a group and the mean of response of that group.} &&\\
\end{alignat*}
$$

- It can be shown that TSS of ANOVA is the sum of $SS_{treat}$ and $SS_{resid}$:

$$
\begin{alignat*}{4}
&& TSS &= SS_{treat} + SS_{resid} &&\\
&& &\text{The initial goal of ANOVA is decide if we could detect} &&\\
&& &\text{a within group signal among the within group noise.} &&\\
\end{alignat*}
$$


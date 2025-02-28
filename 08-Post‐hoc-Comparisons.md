### Post‐hoc Comparisons ###

Post-hoc tests are designed specifically to follow up on a significant ANOVA and pinpoint those differences while controlling for the increased risk of Type I error (false positives) that arises from making multiple comparisons.  There is an increased risk of Type I error in Post-hoc comparison is due to after the data have been seen, researchers are more likely to focus on or single out certain relationships that they see in the data that are not really true relationships from the population. So another way of saying this is that looking at trends in the data artificially increases the rate of Type I  errors.

## Tukey Test ##

Tukey's Test, also known as Tukey's Honestly Significant Difference (HSD) test, is a statistical method used for post-hoc comparisons in the context of analysis of variance (ANOVA). It is designed to determine which specific group means are significantly different from each other after an ANOVA test has indicated that there are significant differences among group means. Tukey's Test is particularly useful when you want to control the family-wise error rate (FWER) while making multiple pairwise comparisons.

** How Tukey's Test Works **
Tukey's Test compares the difference between each pair of group means to a critical value, which is based on the Studentized Range Distribution(SRD). It accounts for the fact that multiple comparisons are being made and adjusts for the increased risk of Type I errors.

- Tukey's Test is especially appropriate when:
   - You have equal sample sizes across groups (though it can be adjusted for unequal sample sizes).
   - The data meet the assumptions of ANOVA (normality, homogeneity of variances, and independence).
   - You want to control the overall Type I error rate (false positives) across all pairwise comparisons.


The test calculates:
1. The difference between each pair of group means $\underline{Y}_j - \underline{Y}_k$, where $\underline{Y}_j \gt \underline{Y}_j$. And $\underline{Y}_j$ and $\underline{Y}_k$ serve as estimators of population mean $\mu_j$ and $\mu_k$
2. The standard error of the difference $\underline{Y}_j - \underline{Y}_k$, which depends on the mean square error (MSE) from the ANOVA $\widehat{\sigma^2}=\dfrac{RSS}{n-J}$ and the no of replications, $r$ (sample size), of each groups, which assumed to be the same (balanced).
3. The test statistic (denoted as $q_{j,k}$) is compared to a critical value from the Studentized Range Distribution(SRD) parameterized by $J$ number of groups and $n-J$ degrees of freedom.

The Tukey method test statistic,$q_{j,k}$, is:

$$
\begin{alignat*}{4}
&& q_{j,k} &= \dfrac{\underline{Y}_j - \underline{Y}_k} {\sqrt{\dfrac{\widehat{\sigma^2}}{r}}} \sim SRD(J,n-J)&& \\
&&    &\text{~} && \\
&&    &\text{where $\widehat{\sigma^2}=\dfrac{RSS}{n-J}$} && \\
&&    &\text{$r$ is the number of replications which requires to be the same} && \\
\end{alignat*}
$$

If the test statistics gives a RSD p-value smaller than the significant level, we have evidence that the j-k pair is not equal.  Since the Tukey Method already take into account for the inflated Type I error, we can compare all pair combinations of treatment group. 

If there are an unequal number of replications, there is a modified version of Tukey method called the Tukey-Cramer method, which allow unequal number of samples in each group.

```ptukey()```

### Steps in Tukey's Test
1. **Perform ANOVA**: First, conduct an ANOVA to determine if there are significant differences among group means. If the ANOVA result is not significant, there is no need for post-hoc tests.
2. **Calculate the HSD**: Use the formula above to compute the critical HSD value.
3. **Compare pairwise differences**: For each pair of group means, calculate the difference and compare it to the HSD value.
4. **Interpret results**: If the difference between two means is larger than the HSD, conclude that the two groups are significantly different.

### Assumptions
Tukey's Test relies on the same assumptions as ANOVA:
1. **Normality**: The data within each group should be approximately normally distributed.
2. **Homogeneity of variances**: The variances across groups should be equal (homoscedasticity). This assumption can be tested using Levene's test or Bartlett's test.
3. **Independence**: Observations should be independent of each other.

If these assumptions are violated, alternative post-hoc tests (e.g., Games-Howell for unequal variances) may be more appropriate.

### Advantages of Tukey's Test
- **Controls the family-wise error rate**: It ensures that the overall Type I error rate remains at the desired level (e.g., 0.05) across all pairwise comparisons.
- **Simplicity**: It is easy to implement and interpret.
- **Works well for balanced designs**: It is particularly effective when sample sizes are equal across groups.

### Limitations
- **Assumes equal variances**: If variances are unequal, Tukey's
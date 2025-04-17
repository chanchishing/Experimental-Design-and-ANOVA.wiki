### Post‐hoc Comparisons ###

Post-hoc tests are designed specifically to follow up on a significant ANOVA and pinpoint those differences while controlling for the increased risk of Type I error (false positives) that arises from making multiple comparisons.  There is an increased risk of Type I error in Post-hoc comparison is due to after the data have been seen, researchers are more likely to focus on or single out certain relationships that they see in the data that are not really true relationships from the population. So another way of saying this is that looking at trends in the data artificially increases the rate of Type I  errors.

Generally there's no agreed upon method for controlling the rate of type I error in post-hoc tests. A conservative method, like the Bonferroni method, will guard against type I errors at the expense of type II errors, this will always be a tradeoff, but the more data we have, the lower we can make both of our errors simultaneously. 

There are other methods for post-hoc tests, including Fisher's Protected Least Significant Difference, or LSD method, and the Sheffe method in addition to the 2 bring out here. 

## Tukey Test ##

Tukey's Test, also known as Tukey's Honestly Significant Difference (HSD) test, is a statistical method used for post-hoc comparisons in the context of analysis of variance (ANOVA). It is designed to determine which specific group means are significantly different from each other after an ANOVA test has indicated that there are significant differences among group means. Tukey's Test is particularly useful when you want to control the family-wise error rate (FWER) while making multiple pairwise comparisons.

** How Tukey's Test Works **
Tukey's Test compares the difference between each pair of group means to a critical value, which is based on the Studentized Range Distribution(SRD). It accounts for the fact that multiple comparisons are being made and adjusts for the increased risk of Type I errors.

- Tukey's Test is especially appropriate when:
   - You have equal (balanced) sample sizes (no. of replications) across groups (for unequal sample sizes, there is a modified version of Tukey Test namely, Tukey-Cramer Test, able to handle unequal sample sizes).
   - The data meet the assumptions of ANOVA (normality, homogeneity of variances, and independence).
   - You want to control the overall Type I error rate (false positives) across all pairwise comparisons.


The test calculates:
1. The difference between each pair of group means $\underline{Y}_j - \underline{Y}_k$, where $\underline{Y}_j \gt \underline{Y}_k$. And $\underline{Y}_j$ and $\underline{Y}_k$ serve as estimators of population mean $\mu_j$ and $\mu_k$
2. The standard error of the difference $\underline{Y}_j - \underline{Y}_k$, which depends on the mean square error (MSE) from the ANOVA $\widehat{\sigma^2}=\dfrac{RSS}{n-J}$ and the no of replications, $r$ (sample size), of each groups, which assumed to be the same (balanced).
3. The test statistic (denoted as $q_{j,k}$) is compared to a critical value from the Studentized Range Distribution(SRD) parameterized by $J$ number of groups and $n-J$ degrees of freedom.

The Tukey method test statistic, $q_{j,k}$, is:

$$
\begin{alignat*}{4}
&& q_{j,k} &= \dfrac{\underline{Y}_j - \underline{Y}_k} {\sqrt{\dfrac{\widehat{\sigma^2}}{r}}} \sim SRD(J,n-J)&& \\
&&    &\text{~} && \\
&&    &\text{where $\widehat{\sigma^2}=\dfrac{RSS}{n-J}$} && \\
&&    &\text{$r$ is the number of replications which requires to be the same} && \\
\end{alignat*}
$$

If the test statistics gives a RSD p-value smaller than the significant level, we have evidence that the j-k pair is not equal.  Since the Tukey Method already take into account for the inflated Type I error, we can compare all pair combinations of treatment group without working family-wise error rate. 

In ```R```, we can make use of the ```ptukey()``` method to lookup the CDF of RSD to do the Tukey Test.  

In addition, there is also ```TukeyHSD()``` function in ```R``` help to do Tukey test, without the need to code all the calculations.  Below is an example

```
# Load the mtcars dataset
data(mtcars)

# Convert cyl to a factor (since it represents groups)
mtcars$cyl <- as.factor(mtcars$cyl)

# Perform ANOVA to test for differences in mpg across cyl
anova_model <- aov(lm(mpg ~ cyl, data = mtcars))

# Check the ANOVA results
# call summary(anova_model) shows the ANOVA table. If the p-value is significant (e.g., < 0.05),   
# you can proceed with Tukey's HSD test to identify which groups differ.
summary(anova_model)

# Perform Tukey's HSD test
tukey_result <- TukeyHSD(anova_model)

# Print the results
# The output will include:
# Pairwise comparisons between groups.
# The difference in means (diff).
# The lower and upper bounds of the 95% confidence interval (lwr and upr).
# The adjusted p-value (p adj) for each comparison.
print(tukey_result)

# Plot the Tukey HSD results
plot(tukey_result, las = 1)
```  

## Bonferroni Correction ##

The Bonferroni Correction adjust the significant level $\alpha$ based on the desired familywise error rate and the number of pairwise comparisons to make using the below formula. 

$$
\begin{alignat*}{4}
&& \alpha_{Bonferroni} &= \dfrac{\alpha_{fw}} {m} && \\
&&    &\text{~} && \\
&&    &\text{where $\alpha_{fw}$ is the desired familywise error rate} && \\
&&    &\text{$m$ is the number pairwise comparison to make} && \\
\end{alignat*}
$$

After getting the adjusted significant level, we can use the adjust significant level to test whether the group means are equal.

The Bonferroni Correction sometimes are conservative (especially when $m$ is large), conservative here means that it produces an $\alpha_{Benferroni}$ that is too small.  We need to note if we make Type I error small, there is increase chance of making Type II errors.


### ```R``` example using pairwise.t.test() ###

```
# Load the mtcars dataset (it's built-in to R)
data(mtcars)

# Ensure that the 'cyl' variable is treated as a factor (grouping variable)
mtcars$cyl <- factor(mtcars$cyl)

# Code on verifying Full F-test of the ANOVA model is significant, not shown here
# ... 

# After confirming ANOVA result is significant, ...
# Perform the pairwise t-test with Bonferroni correction
pairwise.t.test(
  x = mtcars$mpg,
  g = mtcars$cyl,
  p.adjust.method = "bonferroni"
)
```

Suppose we get the below result from pairwise.t.test() [This is just an invented output to explain output interpretation not actual output result from the mtcar dataset.]

```
   4        6
6  0.2084   -
8  0.0002   0.0009
```

This output shows the adjusted p-values for the pairwise comparisons:

- Comparison between 4 and 6 cylinders: The adjusted p-value is approximately 0.2084. If your significance level is 0.05, this suggests that there is no statistically significant difference in mean mpg between cars with 4 cylinders and cars with 6 cylinders after Bonferroni correction.

- Comparison between 4 and 8 cylinders: The adjusted p-value is approximately 0.0002. This is less than 0.05, indicating a statistically significant difference in mean mpg between cars with 4 cylinders and cars with 8 cylinders after Bonferroni correction.

- Comparison between 6 and 8 cylinders: The adjusted p-value is approximately 0.0009. This is also less than 0.05, indicating a statistically significant difference in mean mpg between cars with 6 cylinders and cars with 8 cylinders after Bonferroni correction.

### ```R``` example using p.adjust() ###

```
# Load the mtcars dataset (built-in to R)
data(mtcars)

# Fit a linear model with cyl as a factor (important!)
model <- lm(mpg ~ factor(cyl), data = mtcars) # Treat cyl as categorical

# Get the summary
model_summary <- summary(model)

# Code on verifying Full F-test of the ANOVA model is significant, not shown here
# ... 

# After confirming ANOVA result is significant, ...
# Extract the p-values
p_values <- coef(model_summary)[, "Pr(>|t|)"]

# Adjust p-values using Bonferroni
# You can replace "bonferroni" with any of the other adjustment mentioned supported by p.adjust()
adjusted_p_values <- p.adjust(p_values, method = "bonferroni")

# Print the adjusted p-values to see if the adjusted p-value is smaller than the FER
print(adjusted_p_values)
```

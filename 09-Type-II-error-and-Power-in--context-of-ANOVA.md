### Power of a Statistical Test ###

Power of a statistical test is the ability of a test to identify the Alternative hypothesis, $H_1$ is true.  That is probability to reject the Null hypothesis when the Alternative Hypothesis is true, we can express this idea into a conditional probability expression as below.  In general, has a rule of thumb, we want to achieve a Power of test of 80%, so as our test/experiment is more likely reproducible.  Claims based on test with a too-low power that cannot be reproduce result, may lead to ethical concerns.

$$
\begin{alignat*}{4}
&& \text{Power of Test} &= P(\text{Reject } H_0|H_1) && \\
&&                      &= 1 - P(\text{Fail to Reject } H_0|H_1) && \because P(\text{Fail to Reject } H_0) \text{ is the complement of }  P(\text{Reject } H_0) \\
&&                      &= 1 - P(\text{Type II error}) && \because P(\text{Fail to Reject } H_0|H_1) \text{ is definition of Type II error} \\
&&                      &= 1 - \beta && \beta \text{ is often used as short form of }P(\text{Fail to Reject }) \\
\end{alignat*}
$$

### Factors that affect Power of Test ###
Power of a statistical test is affected by

**1. Sample size**

Other factors being equal, increased Sample size increases Power of test.  In doing ANOVA we can determine the Power of our Test by the sample size or determine the sample size in order to achieve the desired Power of our test.

**2. Effective size**

Effective size is the differences across mean.  Other factors being equal, for a bigger effective size we will have a bigger Power of Test.  But since Effective size is determined by the nature of the response (or sometimes how the experiment is conducted), we often don't have control of its value and therefore cannot adjust it to control Power of Test

**3. Variability**

Power is also affected by within group Variability.  Other factors being equal, a bigger within Variability will decrease the Power of test.  Similar to Effective size, Variability is determined by the nature of the response (or sometimes how the experiment is conducted), we often don't have control of its value and therefore cannot adjust it to control Power of Test

**4. Significance level**

As there is an inherent trade-off between Type I and Type II errors, other factors being equal, increasing the Significant Level (easier to commit Type  I error), a larger value of $\alpha$ of a test will decrease the rate of Type II error and as result we will have a higher Power test.  We are able to choose the Significant level before our test and we should balance the Significant level and Power of test that is tolerable at both ends.

### Power Analyses of Test ###

With the above we can do power Analyses to 

**1. Estimate the power of a study design**

We can fix the significant level, the sample size, variability (from expert knowledge, previous studies), effective size (from expert knowledge, previous studies) to estimate the Power of test; OR

**2. Estimate the sample/replication size needed to achieve a specific power** 

Fix the significant level, the target test power, variability (from expert knowledge, previous studies), effective size (from expert knowledge, previous studies) to estimate sample/replication size to achieve the desired power of test

It is recommended the above analyses should be done before collecting the actual data (Prospective/A-priori Power Analyses) instead of after collecting the data (Retrospective/Post-hoc Power Analyses) i.e. We should do the Power analyses before seeing the sample group mean.

For a balanced (same number of samples/replicates in all groups) ANOVA, the ```power.anova.test()``` method of ```R``` can help to do the above two power analyses.  For un-balanced ANOVA, we will have to run simulation to do Power Analyses.

```
#For a treatment with 3 levels and before seeing the sample group mean
#we want to test if the group mean of the 3 level is 30, 40, 35 with a
#significant level of 0.05.  And we also know from previous study that
#the within-group variance is 8^2

groupmeans=c(30,40,35)
withInVar=8^2
alpha=0.05

#set the power parameter to NULL and R will calculate the power of the test
#for us if our sample size in each group is 9 as below
power.anova.test(groups=length(groupmeans),
                 between.var=var(groupmeans),
                 within.var=withInVar,
                 power=NULL,
                 sig.level=alpha,
                 n=9) 

#set n(no. of replicates) to NULL and power=0.8, R will return the no. of replicates
#required to get the power of 80% (return n in float).  We can then round up the returned
#float to an integer to get the no. of replicates needed
power.anova.test(groups=length(groupmeans),
                 between.var=var(groupmeans),
                 within.var=withInVar,
                 power=0.8,
                 sig.level=alpha,
                 n=NULL)
```

### Prospective Power Analysis vs Retrospective Power Analysis

***Prospective power analysis***  (also called a ***priori power analysis***) is a statistical technique used before collecting data to determine the sample size needed to detect an effect of a given size with a desired level of confidence.

***Retrospective Power Analysis** is conducted after a study has been completed — typically after the data have been collected and analyzed.  It involves calculating the statistical power of the test given the observed effect size, sample size, and alpha level.

Retrospective Power Analysis is controversial and often discouraged for the following reasons:
- Redundant with p-values: If you already have the p-value and observed effect size, calculating power adds little new information.
- Can be misleading: Post hoc power is a function of the p-value — low power is almost always found when the result is non-significant, leading to biased interpretations.
- Better alternative: Instead of post hoc power, it’s more informative to report confidence intervals around the effect size, which show the precision and uncertainty of the estimate.


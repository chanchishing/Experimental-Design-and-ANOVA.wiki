## Follow-up on Rejecting the Null of ANOVA Full F-test

### There is difference but which ? ###

Recall the [Full F-test of ANOVA](https://github.com/chanchishing/Experimental-Design-and-ANOVA/wiki/02-ANOVA-Sums-of-Squares-and-the-F%E2%80%90test#anova-f-test) can only conclude there is diference between group mean, we often needed to follow-up on which group mean is different.

### Planned Comparisons vs Post-hoc Comparisons ###

***Planned comparisons (a priori)*** are specific group differences hypothesized *before* data collection. 

***Post-hoc comparisons (a posteriori)*** explore all possible group differences *after* an ANOVA finds a significant effect, without pre-defined hypotheses. 

After seeing a significant F-test from an ANOVA and then want to determine which specific group means are different from each other, then we needed to you would conduct **post-hoc comparisons**.  The significant F-test tells that there's *at least one* significant difference some where among the means, but it doesn't tell you *where* that difference lies.

Post-hoc tests are designed specifically to follow up on a significant ANOVA and pinpoint those differences while controlling for the increased risk of Type I error (false positives) that arises from making multiple comparisons.  There is an increased risk of Type I error in Post-hoc comparison is due to after the data have been seen, researchers are more likely to focus on or single out certain relationships that they see in the data that are not really true relationships from the population. So another way of saying this is that looking at trends in the data artificially increases the rate of Type I  errors.  Doing Post-hoc tests without account for the increased Type I error is a kind of **Data Dredging**.

If we conduct test on to tell if which group is different from other in ANOVA, we need to consider ***Familywise error rate*** as we are compare means across all pairs $\mu_j-\mu_k = 0$ for all $j \ne k$ treatment group pairs:

$$
\begin{alignat*}{4}
&& P(\text{At least one type I error}) &= 1 - P(\text{no type I errors}) && \\
&&                             &= 1 - (1-0.05)^{6} &&\\
&&                             &\approx 0.26 &&\\
&& &\text{suppose we have $\alpha=0.05$ and $4$ groups then we have ${4\choose2}=6$ pair of  groups} && \\
&& &\text{There is more than $0.25$ chance we have a least one type I error} && \\
\end{alignat*}
$$ 

In Planned Comparison, we usually pre-defined the targeted pairs of group to compare before the test and usually the no. of pairs is much smaller than all combinations of groups.  The effect of familywise error rate is less prominent.

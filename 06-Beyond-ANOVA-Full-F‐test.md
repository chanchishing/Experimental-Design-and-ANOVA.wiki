## Follow-up on Rejecting the Null of ANOVA Full F-test

### There is difference but which ? ###

Recall the [Full F-test of ANOVA](https://github.com/chanchishing/Experimental-Design-and-ANOVA/wiki/02-ANOVA-Sums-of-Squares-and-the-F%E2%80%90test#anova-f-test) can only conclude there is diference between group mean, we often needed to follow-up on which group mean is different.

### Planned Comparisons vs Post-hoc Comparisons ###

After seeing a significant F-test from an ANOVA and then want to determine which specific group means are different from each other, then we needed to you would conduct **post-hoc comparisons**.  The significant F-test tells you that there's *at least one* significant difference somewhere among the means, but it doesn't tell you *where* that difference lies. Post-hoc tests are designed specifically to follow up on a significant ANOVA and pinpoint those differences while controlling for the increased risk of Type I error (false positives) that arises from making multiple comparisons.

***Planned comparisons (a priori)*** are specific group differences hypothesized *before* data collection. 

***Post-hoc comparisons (a posteriori)*** explore all possible group differences *after* an ANOVA finds a significant effect, without pre-defined hypotheses.  

Planned comparisons are more powerful; post-hoc tests control for multiple comparisons, reducing the chance of false positives.
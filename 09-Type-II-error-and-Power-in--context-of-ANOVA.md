# Power of a Statistical Test #

Power of a statistical test is the ability of a test to identify the Alternative hypothesis, $H_1$ is true.  That is probability to reject the Null hypothesis when the Alternative Hypothesis is true, we can express this idea into a conditional probability expression as below.

$$
\begin{alignat*}{4}
&& \text{Power of Test} &= P(\text{Reject } H_0|H_1) && \\
&&                      &= 1 - P(\text{Fail to Reject } H_0|H_1) && \because P(\text{Fail to Reject } H_0) \text{ is the complement of }  P(\text{Reject } H_0) \\
&&                      &= 1 - P(\text{Type II error}) && \because P(\text{Fail to Reject } H_0|H_1) \text{ is definition of Type II error} \\
&&                      &= 1 - \beta && \beta \text{ is often used as short form of }P(\text{Fail to Reject } \\
\end{alignat*}
$$

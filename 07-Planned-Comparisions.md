## **Criteria for Planned Comparisons in ANOVA**

Planned comparisons (also called **a priori contrasts**) are specific hypotheses about group means that are determined **before** conducting an ANOVA. 

Unlike post-hoc tests (which require Type I error adjustments like Bonferroni or Tukey), planned comparisons do not require correction for multiple comparisons as long as they are limited in number and pre-specified.


To ensure valid planned comparisons, the following criteria should be met:

### **1. The Comparisons Must Be Defined Before Data Collection**
- $\alpha, H_0, H_1$ of the test **should** be decided **before** looking at the data to avoid data-driven bias.


### **2. Contrast Coefficients Must Sum to Zero**
- Each planned comparison is expressed as a **contrast**, a linear combination of group means weighted by contrast coefficients.

- A **contrast** is a linear combination of group means that allows us to test specific hypotheses. It takes the form:

$$
\begin{alignat*}{4}
&& \gamma &= c_1 M_1 + c_2 M_2 + ... + c_k M_k && \\
&&    &\text{~} && \\
&&    &\text{where} && \\
&&    &\text{$M_i$ represents the mean of group $i$,} && \\
&&    &\text{ $c_i$ are the contrast coefficients.} && \\
\end{alignat*}
$$

- The sum of the contrast coefficients must be **zero** to ensure a proper comparison of means, this ensure that we are testing **differences between means rather than changing the overall mean**.  If the coefficients didn’t sum to zero, we'd be **changing the overall mean** instead of comparing differences between means. 

### **3. The Comparisons Should Be Independent (Orthogonal)**
- A set of planned comparisons is **orthogonal** if each contrast tests a unique aspect of the data and does not overlap with others.
- Orthogonality is determined by checking that the sum of the products (dot product) of the contrast coefficients for two different comparisons equals zero.
- If contrasts are **not** orthogonal, they are **dependent**, meaning they test overlapping information.

### **4. The Number of Comparisons Should Not Exceed $J - 1$**
- $J$ = number of groups in the ANOVA.
- If there is  $J$ groups, we can make at most $J-1$ **independent** (orthogonal) planned comparisons.

### Example ###

Suppose we want to test the mean of a response $y$ on a treatment group with three levels that the mean of level 2 ($\mu_2$) is greater than the average of the other 2 levels ( $\dfrac {1} {2} (\mu_2 + \mu_3)$ ) or not with significant level $\alpha$.

Our null and alternate hypothesis is:

$$
\begin{alignat*}{4}
&& H_0 &: \mu_2 = \frac {1} {2} (\mu_1 + \mu_3)&& vs \\
&& H_1 &: \mu_2 \gt \frac {1} {2} (\mu_1 + \mu_3)&& \\
\end{alignat*}
$$

The contrast of the test will be

$$
\begin{alignat*}{4}
&& \gamma &= (-\frac{1} {2})\mu_1 + (+1)\mu_2 + (-\frac{1} {2})\mu_3 &&  \\
\end{alignat*}
$$

The criteria for doing Planned Comparisons are met.

- We specified $H_0,H_1,\alpha$ before collecting data to do the test.

- The sum of contrast coefficient is $(- \frac{1} {2}) + (+1) + (- \frac{1} {2}) =0$
  
- Since this example only test on a 1 hypothesis, we do not need to check the contrast coefficient orthogonality; 

- $J$ is 3, therefore $J-1=2$, which is bigger than 1 (the number of hypothesis test). 

Since we do no know the population $\mu$ of different levels, we have to estimate $\gamma$ by using level sample means $\underline{y}$ from the ANOVA data

$$
\begin{alignat*}{4}
&& \widehat{\gamma} &= (-\frac{1} {2})\underline{y_1} + (+1)\underline{y_2} + (-\frac{1} {2})\underline{y_3} &&  \\
\end{alignat*}
$$

Under the assumption our data are Normally Distributed, therefore $\underline{y}$ are also normally distributed.  As a result the distribution of the estimatior, $\widehat{\gamma}$, is sum of Normal distribution which is also Normal and we need to find the mean and variance of $\widehat{\gamma} \sim N(\mu_{\widehat{\gamma}},\sigma^2_{\widehat{\gamma}})$, What is $\mu_\widehat{\gamma}$  and $\sigma^2_\widehat{\gamma}$ ?

By using the properties of [Linear Combinations of Normal Random Variables are Normal](https://github.com/chanchishing/Statistics-Class/wiki/Linear-Combinations-of-Normal-Random-Variables-are-Normal), we have

$$
\begin{alignat*}{4}
&& \mu_{\widehat{\gamma}} &= E[(-\frac{1} {2})\underline{y_1} + (+1)\underline{y_2} + (-\frac{1} {2})\underline{y_3}] &&  \\
&&                        &= -\frac{1} {2}E[\underline{y_1}] + E[\underline{y_2}] -\frac{1} {2}E[\underline{y_3}] &&  \\
&&                        &= (-\frac{1} {2}) \mu_1 + (1)\mu_2 + (- \frac{1} {2}) \mu_3 &&   \because ~E[\underline{y_j}]=\mu_j \\
&&                        &= \gamma &&  \\
\end{alignat*}
$$

$$
\begin{alignat*}{4}
&& \sigma^2_{\widehat{\gamma}} &= Var[(-\frac{1} {2})\underline{y_1} + (+1)\underline{y_2} + (-\frac{1} {2})\underline{y_3}] &&  \\
&&  &= (\frac{1} {4})Var[\underline{y_1}] + (1)Var[\underline{y_2}] + (\frac{1} {4})Var[\underline{y_3}] && \because~Var[aX]=a^2Var[X] \\
&&  &= (\frac{1} {4})\frac{\sigma^2}{n_1} + \frac{\sigma^2}{n_2} + (\frac{1} {4})\frac{\sigma^2}{n_3} &&  \because ~Var[\underline{y_j}]=\frac{\sigma^2}{n_j} \text{ see sidebar}\\
&&  &= \sigma^2(\frac{1} {4n_1} + \frac{1}{n_2} + \frac{1} {4n_2}) &&  \\
\end{alignat*}
$$

The distribution of $\widehat{\gamma} \sim N(\mu_\widehat{\gamma},\sigma^2_\widehat{\gamma})$ became:

$$
\begin{alignat*}{4}
&& \widehat{\gamma} & \sim N(\mu_\widehat{\gamma}=\gamma,\sigma^2_{\widehat{\gamma}}) && \\
\end{alignat*}
$$

We do not know $\sigma^2$ so we also don't know $\sigma^2_{\widehat{\gamma}}$ but we can estimate it using [RSS](https://github.com/chanchishing/Linear-Regression/wiki/02-Coefficient-of-Determination-and-Sum-of-Squares#rss-residual-sum-of-squares).

$$
\begin{alignat*}{4}
&& \widehat{\sigma^2_\widehat{\gamma}} &= \widehat{\sigma^2}(\frac{1} {4n_1} + \frac{1}{n_2} + \frac{1} {4n_2}) && \text{where $\widehat{\sigma^2}=\frac{RSS}{n-J}$} \\
\end{alignat*}
$$

Since we estimate the variance of $\widehat{\gamma}$ using $\widehat{\sigma^2_\widehat{\gamma}}$, the Normal distribution of $\widehat{\gamma}$ became a t-distribution with variance $\widehat{\sigma^2_\widehat{\gamma}}$  of degress of freedom $n-J$:

$$
\begin{alignat*}{4}
&& \widehat{\gamma} & \sim t_{n-J}(\gamma,\widehat{\sigma^2_\widehat{\gamma}}) && \\
\end{alignat*}
$$

We can use this derived t-distribution to test the Hypothesis stated at the beginning of this example

$$
\begin{alignat*}{4}
&& H_0 &: \mu_2 = \frac {1} {2} (\mu_1 + \mu_3)&& vs \\
&& H_1 &: \mu_2 \gt \frac {1} {2} (\mu_1 + \mu_3)&& \\
\end{alignat*}
$$

### Doing Planned Comparisons in R ###

The ```glht()``` function (General Linear Hypotheses Test) in R package ```multicomp``` provides a convenient way to do Planned Comparisons using the model object return from the ```lm()``` method.  We can put the the contrast coefficient into a vector and pass it to the ```linfct()``` parameter of ```glht()``` to do Planned Comparisons 

```
library(multcomp) #load the multicomp package to use glht()

#Suppose y and myTreatment are in myDataFrame; y is the response and myTreatment has 3 levels

lmod = lm(y ~ myTreatment, data = myDataFrame)                             
plnComparision = glht(lmod, linfct = mcp(myTreatment = c(-0.5, 1, -0.5))) #glht = generalized linear hypothesis test
summary(plnComparision)
```

---

Sidebar on $Var[\underline{y_j}]=\frac{\sigma^2}{n_j}$, 

The sample mean $\underline{y_j}$ is:  

$$
\begin{alignat*}{4}
&& \underline{y_j} &= \frac{1}{n_j} \sum_{i=1}^{n_j} y_j  &&\\
\end{alignat*}
$$

To find the variance of $\underline{y_j}$:

$$
\begin{alignat*}{4}
&& Var[\underline{y_j}] &= Var[\frac{1}{n_j} \sum_{i=1}^{n_j} y_j]  &&\\
&&  &= \frac{1}{n_j^2} \sum_{i=1}^{n_j} Var[y_j]  &&\\
&&  &= \frac{1}{n_j^2} \sum_{i=1}^{n_j} \sigma^2  &&\text{ANOVA assume constant variance of $\sigma^2$}\\
&&  &= \frac{1}{n_j^2} \cdot n_j \cdot \sigma^2  &&\\
&&  &= \frac{\sigma^2}{n_j} &&\\
\end{alignat*}
$$

---
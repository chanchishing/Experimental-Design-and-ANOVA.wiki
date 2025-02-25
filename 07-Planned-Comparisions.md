## **Criteria for Planned Comparisons in ANOVA**

Planned comparisons (also called **a priori contrasts**) are specific hypotheses about group means that are determined **before** conducting an ANOVA. 

Unlike post-hoc tests (which require adjustments like Bonferroni or Tukey), planned comparisons do not require correction for multiple comparisons as long as they are limited in number and pre-specified.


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

Suppose we have perform an ANOVA on response $y$ on a treatment group with three levels.  And we want to test if the mean of level 2 ($\mu_2$) is greater than the average of the other 2 levels ( $\dfrac {1} {2} (\mu_2 + \mu_3)$ ) or not.  Our null and alternate hypothesis will be:

$$
\begin{alignat*}{4}
&& H_0 &: \mu_2 = \frac {1} {2} (\mu_1 + \mu_3)&& vs \\
&& H_1 &: \mu_2 \gt \frac {1} {2} (\mu_1 + \mu_3)&& \\
\end{alignat*}
$$

  


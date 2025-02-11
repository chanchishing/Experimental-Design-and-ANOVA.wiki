### **ANOVA and Linear Regression**

#### **Basline Group**
In ANOVA, researchers often conceptually treat one group as the reference for interpreting results. For example, in an experiment with a control group and multiple treatment groups, the control group is often considered the "baseline" or reference group.
The goal might be to see how the treatment groups differ from this baseline.

#### **Indicator Variables**
In ANOVA, we use **indicator (dummy)** variables to encode group membership. For $j=1, \dots, J$, $J$ is the no. of groups:
- $x_{ij} = 1$ if observation $i$ belongs to group $j$; otherwize $x_{ij} = 0$.

The baseline group is the group for which all $x_{ij} = 0$ (i.e., it is not represented by any of the dummy variables).

#### **ANOVA as Linear Regression Model**
The ANOVA model can be written as a linear regression model for the $i$-th observation:

$$
\begin{alignat*}{4}
&&y_i &= \beta_0 + \beta_1 x_{i1} + \beta_2 x_{i2} + \dots + \beta_j x_{ij} + \epsilon_i && \\
&&\text{where}    &\text{$y_i$ is the response variable for the $i$ -th observation} && \\
&&    &\text{$x_{ij}$ are indicator (dummy) variables for the group membership}  && \\
&&    &\text{$\beta_0$ is the mean response for the baseline group}  && \\
&&    &\text{$\epsilon_i$ is assumed to be randomness of observation and is normally distributed i.e. $\epsilon_i \sim N(0,\sigma^2)$}  && \\
\end{alignat*}
$$

Write out the above equation for all the $n$ observations in matrix and vectors form: 

$$
\begin{alignat*}{5}
        \vec{y}~~~~          &=& X~~~~~~~~~~~~~~~~~~~~ & ~~~~~ \vec{\beta} & + & ~~~~~ \vec{\epsilon} &\\
        \begin{pmatrix}
           y_{1} \\
           y_{2} \\
           \vdots \\
           y_{n}
         \end{pmatrix} &=& \begin{pmatrix} 
                           1 ~~~ x_{1,1} ~~~ x_{1,2} ~~ \cdots ~~~ x_{1,j} \\
                           1 ~~~ x_{2,1} ~~~ x_{2,2} ~~ \cdots ~~~ x_{2,j}\\
                           ~ \vdots  ~~~ \vdots  ~~ \vdots ~~ \ddots ~~~ \vdots \\
                           1 ~~~ x_{n,1} ~~~ x_{n,2} ~~ \cdots ~~~ x_{n,j}\\ 
                           \end{pmatrix}    & \begin{pmatrix}
                                                  \beta_{0} \\
                                                  \beta_{1} \\
                                                  \vdots \\
                                                  \beta_{j}
                                               \end{pmatrix} & + &  \begin{pmatrix}
                                                                       \epsilon_{0} \\
                                                                       \epsilon_{1} \\
                                                                       \vdots \\
                                                                       \epsilon_{n}
                                                                     \end{pmatrix} & \\
\end{alignat*}
$$

Recall the [Least Square Solution](https://github.com/chanchishing/Linear-Regression/wiki/01-Linear-Regression-Model#least-square) of Linear Regression that we can find $\widehat{\vec{\beta}}$ by finding the inverse of $(X^TX)$:

$$
\begin{alignat*}{4}
&& \widehat{\vec{\beta}}  &= (X^TX)^{-1}X^T\vec{y}  &&\text{;assume $(X^TX)^{-1}$ exist}\\
\end{alignat*}
$$

Note: if we encode all $J$ dummy variable into $X$ with all 1's in the intercept term in column 1 of $X$, this introduces perfect multicollinearity — the intercept column is linearly dependent on the dummy variable columns (as only a single $X_{ij}$ in a row will be 1).  $(X^TX)^{-1}$ will not exists.  To aovid this situation in ANOVA, 1 of the dummy variables will be removed from $X$, the ANOVA equation will  becomes:

$$
\begin{alignat*}{5}
        \vec{y}~~~~          &=& X~~~~~~~~~~~~~~~~~~~~ & ~~~~~ \vec{\beta} & + & ~~~~~ \vec{\epsilon} &\\
        \begin{pmatrix}
           y_{1} \\
           y_{2} \\
           \vdots \\
           y_{n}
         \end{pmatrix} &=& \begin{pmatrix} 
                           1 ~~~ x_{1,1} ~~~ x_{1,2} ~~ \cdots ~~~ x_{1,J-1} \\
                           1 ~~~ x_{2,1} ~~~ x_{2,2} ~~ \cdots ~~~ x_{2,J-1}\\
                           ~ \vdots  ~~~ \vdots  ~~ \vdots ~~ \ddots ~~~ \vdots \\
                           1 ~~~ x_{n,1} ~~~ x_{n,2} ~~ \cdots ~~~ x_{n,J-1}\\ 
                           \end{pmatrix}    & \begin{pmatrix}
                                                  \beta_{0} \\
                                                  \beta_{1} \\
                                                  \vdots \\
                                                  \beta_{J-1}
                                               \end{pmatrix} & + &  \begin{pmatrix}
                                                                       \epsilon_{0} \\
                                                                       \epsilon_{1} \\
                                                                       \vdots \\
                                                                       \epsilon_{n}
                                                                     \end{pmatrix} & \\
\end{alignat*}
$$

Typically researcher will choose to remove the **Baseline Group** from $X$.  This allows the remaining dummy variable coefficients to be interpreted as effects relative to the base group, which is intuitive and meaningful in most research contexts.

- The intercept (constant term) in the model represents the outcome value for the base group (assuming all other predictors are zero).
- The coefficients for the remaining dummy variables represent the difference in the outcome between each category and the base group.


### **Group Means**
The expected value (mean) of reponse,$\overline{y}_j$ for each group can be computed as:
- For the baseline group: $\overline{y_0} = \beta_0$
- For the $j$-th group: $\overline{y}_j = \beta_0 + \beta_j$

Thus, the difference between the expected mean of the \(j\)-th group and the baseline group is:

\[
\mathbb{E}[y_i \,|\, \text{group } j] - \mathbb{E}[y_i \,|\, \text{baseline group}] = (\beta_0 + \beta_j) - \beta_0 = \beta_j.
\]

---

### 4. **Interpretation of \(\hat{\beta}_j\)**
The coefficient \(\hat{\beta}_j\) (the estimated value of \(\beta_j\)) represents the estimated difference in the mean response between the baseline group and the \(j\)-th group. 

This is why \(\hat{\beta}_j\) is interpreted as the expected change in the mean of the response from the baseline group to the \(j\)-th group.

---

### 5. **Key Assumptions**
This interpretation holds under the assumptions of the ANOVA model, particularly:
- The relationship between the response and the predictors is linear.
- The residuals (\(\epsilon_i\)) are independent and identically distributed with mean 0 and constant variance (\(\sigma^2\)).
### **ANOVA and Linear Regression**

#### **Basline Group**
In ANOVA, researchers often conceptually treat one group as the reference for interpreting results. For example, in an experiment with a control group and multiple treatment groups, the control group is often considered the "baseline" or reference group.
The goal might be to see how the treatment groups differ from this baseline.

#### **Indicator Variables**
In ANOVA, we use **indicator (dummy)** variables to encode group membership. For $j=1, \dots, J$, $J$ is the no. of groups:
- $z_{ij} = 1$ if observation $i$ belongs to group $j$; otherwize $z_{ij} = 0$.


#### **ANOVA as Linear Regression Model**
The ANOVA model can be written as a linear regression model for the $i$-th observation:

$$
\begin{alignat*}{4}
&&y_i &= \beta_0 + \beta_1 z_{i1} + \beta_2 z_{i2} + \dots + \beta_j z_{ij} + \epsilon_i && \\
&&\text{where}    &\text{$y_i$ is the response variable for the $i$ -th observation} && \\
&&    &\text{$z_{ij}$ are indicator (dummy) variables for the group membership}  && \\
&&    &\text{$\beta_0$ is the mean response for the baseline group}  && \\
&&    &\text{$\epsilon_i$ is assumed to be randomness of observation and is normally distributed i.e. $\epsilon_i \sim N(0,\sigma^2)$}  && \\
\end{alignat*}
$$

Write out the above equation for all the $n$ observations in matrix and vectors form: 

$$
\begin{alignat*}{5}
        \vec{y}~~~~          &=& Z~~~~~~~~~~~~~~~~~~~~ & ~~~~~ \vec{\beta} & + & ~~~~~ \vec{\epsilon} &\\
        \begin{pmatrix}
           y_{1} \\
           y_{2} \\
           \vdots \\
           y_{n}
         \end{pmatrix} &=& \begin{pmatrix} 
                           1 ~~~ z_{1,1} ~~~ z_{1,2} ~~ \cdots ~~~ z_{1,j} \\
                           1 ~~~ z_{2,1} ~~~ z_{2,2} ~~ \cdots ~~~ z_{2,j}\\
                           ~ \vdots  ~~~ \vdots  ~~ \vdots ~~ \ddots ~~~ \vdots \\
                           1 ~~~ z_{n,1} ~~~ z_{n,2} ~~ \cdots ~~~ z_{n,j}\\ 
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

Recall the [Least Square Solution](https://github.com/chanchishing/Linear-Regression/wiki/01-Linear-Regression-Model#least-square) of Linear Regression that we can find $\widehat{\vec{\beta}}$ by finding the inverse of $(Z^TZ)$:

$$
\begin{alignat*}{4}
&& \widehat{\vec{\beta}}  &= (Z^TZ)^{-1}Z^T\vec{y}  &&\text{;assume $(Z^TZ)^{-1}$ exist}\\
\end{alignat*}
$$

Note: if we encode all $J$ dummy variable into $Z$ with all 1's in the intercept term in column 1 of $Z$, this introduces perfect multicollinearity — the intercept column is linearly dependent on the dummy variable columns (as only a single $Z_{ij}$ in a row will be 1).  $(Z^TZ)^{-1}$ will not exists.  To avoid this situation in ANOVA, 1 of the dummy variables will be removed from $Z$, the ANOVA equation will  becomes:

$$
\begin{alignat*}{5}
        \vec{y}~~~~          &=& Z~~~~~~~~~~~~~~~~~~~~ & ~~~~~ \vec{\beta} & + & ~~~~~ \vec{\epsilon} &\\
        \begin{pmatrix}
           y_{1} \\
           y_{2} \\
           \vdots \\
           y_{n}
         \end{pmatrix} &=& \begin{pmatrix} 
                           1 ~~~ z_{1,1} ~~~ z_{1,2} ~~ \cdots ~~~ z_{1,J-1} \\
                           1 ~~~ z_{2,1} ~~~ z_{2,2} ~~ \cdots ~~~ z_{2,J-1}\\
                           ~ \vdots  ~~~ \vdots  ~~ \vdots ~~ \ddots ~~~ \vdots \\
                           1 ~~~ z_{n,1} ~~~ x_{n,2} ~~ \cdots ~~~ z_{n,J-1}\\ 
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

Typically researcher will choose to remove the **Baseline Group** from $Z$.  The baseline group is the group for which all $z_{ij} = 0$ (i.e., it is not represented by any of the dummy variables).  This allows the remaining dummy variable coefficients to be interpreted as effects relative to the base group, which is intuitive and meaningful in most research contexts.

- The intercept (constant term) in the model represents the outcome value for the base group (all other predictors are zero).
- The coefficients for the remaining dummy variables represent the difference in the outcome between each category and the base group.


### **Estimated Mean of Response of different group**
- For the baseline group: $\widehat{y}_{baseline~group} = \widehat{\beta}_0$
- For the other $J-1$ non-baseline group,: $\widehat{y}_j = \widehat{\beta}_0 + \widehat{\beta}_j$

Thus, the difference between the expected mean of the $j$-th group and the baseline group is $\widehat{\beta}_j$.  The coefficient $\widehat{\beta}_j$ (the estimated value of $\beta_j$) represents the estimated difference in the mean response between the baseline group and the $j$-th group. 


### **Key Assumptions**
This interpretation holds under the assumptions of the ANOVA model, particularly:
- The relationship between the response and the predictors is linear.
- The residuals $\epsilon_i$ are independent and identical normally distributed with mean 0 and constant variance $\sigma^2$.
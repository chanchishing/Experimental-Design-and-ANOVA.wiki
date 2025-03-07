
### Interaction Plot ###

An **interaction plot** is used to visualize the interaction effects between two or more independent variables (factors) on a dependent variable (response). It is commonly used to understand how the effect of one independent variable on the dependent variable changes depending on the level of another independent variable.

- The **x-axis** typically represents the levels of one independent variable (factor A).
- The **y-axis** represents the dependent variable (response), the y-axis typically represents the sample mean of the dependent variable (response) for each combination of the levels of the independent variables (factors)
- Separate lines are plotted for each level of the second independent variable (factor B).
- Each line shows how the dependent variable changes across the levels of factor A for a specific level of factor B.

**Interaction**:
- An **interaction** exists if the lines are not parallel. Non-parallel lines indicate that the effect of one factor on the response depends on the level of the other factor.
- If the lines are parallel, it suggests no interaction, meaning the effect of one factor is consistent across the levels of the other factor.


**Interpretation Example 1**

<img src="https://github.com/chanchishing/Experimental-Design-and-ANOVA/blob/main/image/Interaction-plot%201.png"  width="400" />

For the above plot 
- Although lines are not perfectly parallel, but they are close to parallel.  A strong interaction would show clear crossing or a large divergence/convergence of lines.  
- Differences between groups are somewhat consistent, while there is some variation, it does not appear dramatic.  

Conclusion  
- There might be a weak interaction, but it does not seem strong based on this plot.  
- A **two-way ANOVA with an interaction term** would be needed to confirm whether the interaction is statistically significant.  


<br>

**Interpretation Example 2**

<img src="https://github.com/chanchishing/Experimental-Design-and-ANOVA/blob/main/image/Interaction-plot%202.png"  width="400" />

For the above plot 

- Lines are not parallel, The TRUE (gray) and FALSE (black) lines diverge significantly, showing that the effect of A on y depends on B.
- The lines cross,  at level "b" of A, the two groups behave differently, and at level "c," the gap between them becomes larger.
- Non-uniform group differences, the difference between TRUE and FALSE is not consistent across levels of A, which suggests an interaction effect.

Conclusion
- There is interaction effect between factors A and B, meaning that the impact of A on y is different depending on the level of B.

<br>

<img src="https://github.com/chanchishing/Experimental-Design-and-ANOVA/blob/main/image/Interaction-plot%203.png"  width="400" />

For the above plot, 

- Lines are not parallel,  → This indicates that factor A’s effect on y depends on factor B.
- Opposing trends, For B = FALSE (black line): y increases as A moves from "a" to "c"; For B = TRUE (gray line): y decreases as A moves from "a" to "c". This means that the effect of A is reversed depending on whether B is TRUE or FALSE.

Conclusion
- There is interaction effect between factors A and B
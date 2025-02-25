## **Criteria for Planned Comparisons in ANOVA**

Planned comparisons (also called **a priori contrasts**) are specific hypotheses about group means that are determined **before** conducting an ANOVA. 

To ensure valid planned comparisons, the following criteria should be met:

### **1. The Comparisons Must Be Defined Before Data Collection**
- $\alpha, H_0, H_1$ of the test **should** be decided **before** looking at the data to avoid data-driven bias.


### **2. Contrast Coefficients Must Sum to Zero**
- Each planned comparison is expressed as a **contrast**, a linear combination of group means weighted by contrast coefficients.

- A **contrast** is a linear combination of group means that allows us to test specific hypotheses. It takes the form:

$$
\begin{alignat*}{4}
&& L &= c_1 M_1 + c_2 M_2 + ... + c_k M_k && \\
&&    &\text{~} && \\
&&    &\text{where} && \\
&&    &\text{$M_i$ represents the mean of group $i$,} && \\
&&    &\text{ $c_i$ are the contrast coefficients.} && \\
\end{alignat*}
$$

- The sum of the contrast coefficients must be **zero** to ensure a proper comparison of means, this ensure that we are testing **differences between means rather than changing the overall mean**.  If the coefficients didn’t sum to zero, we'd be **changing the overall mean** instead of comparing differences between means. 

### **3. The Comparisons Should Be Independent (Orthogonal)**
- A set of planned comparisons is **orthogonal** if each contrast tests a unique aspect of the data and does not overlap with others.
- Orthogonality is determined by checking that the sum of the **products** of the contrast coefficients for two different comparisons equals **zero**:

  \[
  \sum (C_1 \times C_2) = 0
  \]

  **Example of Two Orthogonal Contrasts for Three Groups (A, B, C):**
  - **Contrast 1 (A vs. B and C equally):** \( C_1 = (1, -0.5, -0.5) \)
  - **Contrast 2 (B vs. C):** \( C_2 = (0, 1, -1) \)
  
  Checking orthogonality:
  \[
  (1 \times 0) + (-0.5 \times 1) + (-0.5 \times -1) = 0
  \]
  Since the sum is **0**, the contrasts are orthogonal.

- If contrasts are **not** orthogonal, they are **dependent**, meaning they test overlapping information.

---

### **4. The Number of Comparisons Should Not Exceed \( k - 1 \)**
- **\( k \) = number of groups** in the ANOVA.
- If you have \( k \) groups, you can make at most \( k - 1 \) **independent** (orthogonal) planned comparisons.
- If more than \( k - 1 \) comparisons are made, some will be redundant or dependent.

---

### **5. Use of Correct Statistical Test (t-test or F-test)**
- Each planned comparison can be tested using a **t-test** or an **F-test** (for multiple contrasts).
- The **error term** (Mean Square Error, MSE) comes from the overall ANOVA.

---

### **6. No Need for Multiple Comparison Correction (If Limited and Pre-Planned)**
- Unlike post-hoc tests (which require adjustments like Bonferroni or Tukey), planned comparisons **do not require** correction for multiple comparisons as long as they are limited in number and pre-specified.
- However, if multiple non-orthogonal comparisons are conducted, a correction may be necessary.

---

### **7. Interpretability & Theoretical Justification**
- The contrasts should be meaningful and interpretable within the context of the research question.
- Arbitrary or data-driven contrasts should be avoided to ensure valid conclusions.

---

### **Summary Table: Key Criteria for Planned Comparisons**
| **Criterion** | **Description** |
|--------------|---------------|
| **Pre-specified** | Must be determined before data collection based on theory. |
| **Sum to Zero** | Contrast coefficients must add up to 0. |
| **Independence (Orthogonality)** | Comparisons should not overlap (sum of products = 0). |
| **Limited in Number** | At most \( k - 1 \) independent contrasts. |
| **Uses Correct Statistical Test** | Uses t-test or F-test for contrasts. |
| **No Multiple Comparison Correction Needed** | If limited and pre-planned, no correction is needed. |
| **Meaningful Hypotheses** | Comparisons should be theoretically and practically justified. |

---

### **Example: Planned Comparisons in a 3-Group Case (A, B, C)**
- Suppose we have three treatment groups and want to test:
  1. **Does A differ from the average of B & C?** → \( C_1 = (1, -0.5, -0.5) \)
  2. **Does B differ from C?** → \( C_2 = (0, 1, -1) \)

  These two contrasts are:
  - **Valid** (sum to zero).
  - **Orthogonal** (independent).
  - **Meaningful** (theoretical justification).

---

### **Conclusion**
Planned comparisons are a powerful way to test specific hypotheses within an ANOVA framework. By ensuring they meet the criteria above—pre-specification, sum-to-zero contrasts, independence, and correct statistical testing—you can draw valid and interpretable conclusions from your data.
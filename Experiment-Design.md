## Causation Models ##

### 1. Probabilistic Model

In the Probabilistic Model, causation is understood in terms of how the occurrence of one event (the cause) affects the probability of another event (the effect).

- **Example**: "The rain caused the grass to become wet."
  
  - **Interpretation**: If we observe that it rained, the probability that the grass is wet increases significantly compared to when it did not rain. We can express this relationship statistically.
  
  - **Mathematical Representation**: The rain caused the grass to become wet if the below is true=>
    
    $P(\text{Grass is wet} \mid \text{Rain}) > P(\text{Grass is wet})$
    
    Here, $P(\text{Grass is wet} \mid \text{Rain})$ is the conditional probability that the grass is wet given that it rained, and $P(\text{Grass is wet})$ is the probability that the grass is wet.

### 2. Counterfactual Model

In the Counterfactual Model, causation is understood in terms of what would have happened if the cause had not occurred. This model focuses on hypothetical scenarios.

- **Example**: "The rain caused the grass to become wet."
  
  - **Interpretation**: If it had not rained, the grass would not be wet. This model emphasizes the hypothetical scenario where the cause (rain) is absent.
  
  - **Mathematical Representation**:
    \[
    \text{If it had not rained, then the grass would not be wet.}
    \]
    This can be formalized using counterfactual conditionals:
    \[
    \neg \text{Rain} \rightarrow \neg (\text{Grass is wet})
    \]
    This means that in the absence of rain, the grass would not be wet.

### 3. Structural Equation Causation

In the Structural Equation Causation model, causation is understood through a set of equations that describe how variables influence each other. This model is often used in systems where multiple variables interact.

- **Example**: "The rain caused the grass to become wet."
  
  - **Interpretation**: We can describe the relationship between rain and the wetness of the grass using a structural equation. Let's denote:
    - \( R \) as the amount of rain (cause)
    - \( W \) as the wetness of the grass (effect)
  
  - **Mathematical Representation**:
    \[
    W = f(R, Z)
    \]
    Here, \( f \) is a function that describes how the wetness of the grass \( W \) depends on the amount of rain \( R \) and other factors \( Z \) (such as the type of grass, soil properties, etc.). For simplicity, we might assume:
    \[
    W = R + Z
    \]
    where \( Z \) is a constant or a variable that represents other contributing factors.

### Summary

- **Probabilistic Model**: Focuses on how the occurrence of rain increases the probability of the grass being wet.
- **Counterfactual Model**: Focuses on what would have happened if it had not rained (i.e., the grass would not be wet).
- **Structural Equation Causation**: Describes the relationship between rain and the wetness of the grass using a functional equation.

Each model provides a different perspective on understanding the causal relationship between rain and the wetness of the grass.




**Experimental Unit:**

- Experimental Units are entities to which a treatment are applied.

**Replication:**

- Replication is the process of independently assigning the treatment to several experimental units.


**Sampling Unit:**

- Sampling/Observational Units are entities on which the response is measured.

<br>

**Example**

Company X performs an  experiment to compare effects of 4 different advertising campaigns for improving click rates.  Four social media platform are chosen to host the ad campaigns, each of which will show the ad to 1000 internet users. The experimenter randomly assign each campaign to one of the 4 social media platform.

**Treatment**: Advertising Campaigns and the treatment has 4 levels

**Experiment Unit**: The 4 social media platforms. It is because the social media platforms are the entities to which the treatments are applied. They're randomly assigned to those social media platforms. 

**Sampling Unit**: The individual Internet users that are on those platforms are the sampling units.  It is because the Internet users are the entities on which we measure the response, namely whether they clicked on the ad or not. 

**Replication**: There is no replication in this experiment, as there are 4 campaigns and we also have 4 experiment unit.  Each treatment is only tested on 1 (not several) experiment unit.
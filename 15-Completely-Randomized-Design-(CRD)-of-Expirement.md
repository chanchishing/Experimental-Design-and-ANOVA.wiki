
### Randomized Experiment ###

In a **Randomized Experiment**, experiment units are assigned to and experimental group by a chance process (e.g. by assigning a Bernoulli random number to each unit).  Randomization minimize any potential biases or judgement, there are serval variations of randomized experimental designs.  


### Completely Randomized Design (CRD) ###

In a **Completely Randomized Design (CRD)**, treatment levels are assigned to  experimental units so that each experimental unit had the same chance of receiving any treatment.  CRD helps justify the assumption of [Conditions for Establishing Causation](https://github.com/chanchishing/Experimental-Design-and-ANOVA/wiki/14-Experiment-Design-Basic).

- A CRD analyzed by an ANOVA model allow us to establish whether there's an empirical association that exists between the predictor variables and the response.  The ANOVA model analyzes using statistical techniques can help us understand whether that the association actually exists in the population.

-  The CRD helps us justify and understand that second assumption of correct temporal relationship.  We given the treatment first, that comes first in time and then we can measure the response to see if we have the correct temporal relationship. 

- Randomization helps us justify the non-spuriousness assumption.  Randomization avoid treatment being assigned to experiment unit in a systematic way (e.g. assign treatment by age group), this avoid the argument that the difference in measured response is the effect of the system of assignment (age) instead of the treatment being tested.

Note CRD is inappropriate for **heterogeneous experimental units**.  For example, 3 different species of plants is used to conduct experiment to test the effectiveness of three different types of fertilizers on their growth (weight increase) and each species receive a specific type of fertilizer.




------------------

No, you cannot assign more than one experimental unit to a combination of a block-treatment level pair in a *standard* Randomized Complete Block Design (RCBD).  The defining characteristic of a *standard* RCBD is that each treatment appears *exactly once* within each block.  Here's a breakdown of why, and what alternatives you have if you want replication within block-treatment combinations:

**Why RCBD Requires One Unit Per Block-Treatment Combination:**

1.  **Complete:**  The "complete" part of the name means that *every* treatment is present in *every* block.  This is the fundamental structure.

2.  **Randomized:** Within each block, the treatments are assigned *randomly* to the experimental units.  This randomization helps control for unknown or uncontrollable sources of variation within the block.

3.  **One Observation Per Cell:** The core assumption and design principle is that you have one experimental unit (and therefore one observation) for each unique combination of a block and a treatment.  This allows you to isolate the treatment effect by controlling for the block effect. The ANOVA table is created with this assumption.

4. **Degrees of Freedom** The degrees of freedom for the error term in a RCBD ANOVA is calculated as (b-1)(t-1) where b = number of blocks and t= number of treatments. If there are more than experimental unit per block-treatment combination, the degrees of freedom will be wrong.

**What Happens If You Violate This?**

If you had multiple experimental units per block-treatment combination in a design you *thought* was an RCBD, you would have several problems:

*   **Incorrect Analysis:**  The standard RCBD ANOVA would be inappropriate.  You would be underestimating the true variability within each block-treatment combination, leading to an inflated F-statistic for the treatment effect and a higher risk of a Type I error (falsely concluding a treatment effect exists).
*   **Loss of Efficiency:** While you might think more data is always better, the RCBD's strength comes from carefully controlling block variability.  Simply adding more units within the same block-treatment combination doesn't improve your ability to isolate the treatment effect as efficiently as adding more blocks (or using a different design).

**Alternatives if You Want Replication Within Block-Treatment Combinations:**

If you have the resources and need to have multiple experimental units per block-treatment combination, you need a different experimental design. Here are the most common options:

1.  **Generalized Randomized Block Design (GRBD):** This is the direct extension of the RCBD.  In a GRBD, you have *n* experimental units assigned to *each* block-treatment combination, where *n* is a constant greater than 1.  The analysis is a two-way ANOVA with interaction, where the block x treatment interaction term becomes your error term.

    *   **Example:**  You have 4 blocks, 3 treatments, and you assign *2* plants to each block-treatment combination.  You have a total of 4 * 3 * 2 = 24 plants.

2.  **Split-Plot Design:** This is used when you have two factors, and one is harder to randomize than the other.  The "hard-to-randomize" factor is applied to whole plots (analogous to blocks), and the "easier-to-randomize" factor is applied to subplots within the whole plots.  This isn't *exactly* the same as replicating within a block-treatment combination, but it's a common design when full randomization is difficult.

    *   **Example:**  You have different irrigation methods (hard to change on a small scale) applied to large fields (whole plots).  Within each field, you have different fertilizer types (easier to apply to smaller areas) applied to subplots.

3.  **Repeated Measures Design:** If your "experimental units" are subjects (people, animals) and you apply *all* treatments to *each* subject over time, you have a repeated measures design.  The subject acts as the block, and the treatments are applied within each subject.  This is a very powerful design for controlling individual variability.

    *   **Example:**  Testing different drug dosages on the same group of patients, with each patient receiving all dosages in a randomized order, with appropriate washout periods between dosages.

4. **Completely Randomized Design (CRD) with blocking variable**: Ignore the block. If you have a blocking variable, but it is not a main factor of interest, and you replicate the treatments within each block, you could potentially just ignore the blocking in the analysis. This is generally *not* recommended, as you lose the benefits of blocking (reduced error variance), but *if* the block effect is truly negligible, and the design is balanced.

**In summary:** A standard RCBD *requires* one experimental unit per block-treatment combination. If you need replication within those combinations, you must use a different, more complex experimental design like a GRBD, Split-Plot, or Repeated Measures design, and the analysis must be adjusted accordingly. Using the wrong analysis will lead to incorrect conclusions.
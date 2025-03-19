## Randomized Complete Block Design ##

The key feature to a **Randomized Complete Block Design (RCBD)** is the notion of blocking. Blocking is a technique used to indicate other factors in our experiment, which contribute to undesirable variation and sometime blocking variables are called **nuisance variables**, and blocking techniques can be used in experimental designs to control sources of variation. 

In a RCBD, units are first divided into homogeneous blocks before they are randomly assigned to a treatment group.

In Design of Experiment, the general rule to decide Block or Randomize is, "Block what you can control; Randomize what you cannot".  The below table illustrate this idea.

|  Nuisance Variable  |   Known | Unknown |
|---------------------|---------|---------|
| Controllable        | Block Design |  - |
| Uncontrollable      | ANCOVA       | Completely Randomized Design|

- Controllable here means the experimenter is able to measure and assign different levels of  the Nuissance Variabe to experiment units; 

- Uncontrollable means the experimenter is unable to assign the Nuisance Variable to experiment units but just able to measure its level, so it is impossible to do Blocking in the experiment.  

- Unknown Nuisance Variable means the experimenter does not know if there exists Nusiance viraiable or not, so the only option is to use Completely Radomized Design CRD.

### Model Randomized Complete Block Design ###

We can model a RCBD with 1 treatment factor and 1 blocking factor using 2-Way ANOVA model.  Let $\tau$ be the treatment factor with $J$ levels and $\alpha$ be the block factor with $K$ levels.  


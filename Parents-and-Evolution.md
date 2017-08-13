# How does parent number affect evolution?

## Measurement

There are a few different ways to measure the strength of evolution in a genealogy network. The method that I focus on I call the **d0** measurement (short for _derivative of target trait abundance at generation 0_). The requirements for taking the d0 is that the genealogy have at least one trait with at least two available trait states for the members to have, one of which will be the _target_ trait. The initial conditions of the genealogy will heavily influence the d0 measurement, and I suggest starting the genealogy with, perhaps, 50% one trait and 50% another (or others), and deciding on a **trait ratio** to use consistently.

To take the d0 of a genealogy, first you need to generate a plot of the percent abundance of the target trait in members among each generation's population. Lets call the target trait ```RED```, and have one other trait available – ```BLUE``` (this will be a single-trait chromosome model). For example, in Gen0, RED might have 50% abundance, so the graph will contain point (0,0.5). Next, take an exponential regression of the resulting plot. Finally, the d0 measurement is of the derivative of this exponential regression at x=0. The code that implements this is in ```genealogy_inspector.py```. All of the experiements in this section use ```Age Factor = 0``` and ```Popular Factor = 0```.

## Experiment 1 - Single Traits

The d0 measurement fluctuates highly with the random processes that are involved in generating a genealogy. In order to take accurate measurements, then, I needed to take the d0 of 1000 genealogies, all created with the same parameters (in this instance, the relevant variable is parent number), and take the mean of those measurements to be the d0 for that type of genealogy. For each test in this experiment, I created genealogies with the following parameters:

| Parameter | Value |
| --- | --- |
| Generations | 2 |
| Members per Generation | 100 |
| Trait Factor | 1 |
| Trait Mode | STC |

The following graph exhibits the linearly regressed and quadratically regressed relations between parent number and d0, where parent number is in the range 1-15 odds.

**Linear:**

![](https://github.com/Riib11/Assets/raw/master/genealogy_visuals/experiments/parents_and_evolution/parents_test_linear_1-15.png)

So, it seems that there is a negative linear correlation between parent number and evolutionary strength. The linear regression has a slope of -0.002933. In other words: the more parents that are needed to make members in a genealogical system, the less quickly natural selection will have the stronger traits take over the population. It seems, though, that the effect of parent number isn't _dramatic_, but definitely present. I have not delved yet into an exact intuition of the scale of d0 is; perhaps a 0.0029 change in d0 is extremely significant, or maybe it doesn't make that much of a difference.

The problem with this experiment is that is counters an important intuition. At ```parents = possible_parents```, there should be no selection happening since all possible parents will contribute to each member's available trait pool. Of course, this is only relevant if generation sizes are relevant if I am just looking at the slope between the first and second generation. The falloff due to increasing parent number predicted by the above figure cannot be accurate, for it must smoothly end at ```derivative = 0```. So the relationship cannot continue to be linear.

Looking at a larger range of parent values, and implementing a quadratic regression fit line, I found that the relationship does indeed following this intuition.

**Quadratic**

![](https://github.com/Riib11/Assets/raw/master/genealogy_visuals/experiments/parents_and_evolution/parents_test_FS_r2_parents1-90_gensize100_quadratic.png)

Of course, this is a very simplistic system, and I think that more interesting results may appear in the next experiment, when this test is done for a MTC genealogy, with different operators on the traits.

## Experiment 2

For each test in this experiment, I created genealogies with the following parameters:

| Parameter | Value |
| --- | --- |
| Generations | 2 |
| Members per Generation | 10 |
| Trait Factors | [2,32,512] |
| Trait Mode | MTC - SUM |

So here, there are three traits in the multitrait chromosomes, each independent of each other in terms of identity. Their respective fitness values combine using the ```SUM``` function to produce the total effect of a member's set of traits on their total fitness. The hypothesis is that the relationship between evolution rate and parents will be qualitatively different that the relationship seen in Experiment 1 with the single trait genealogies.

![](https://github.com/Riib11/Assets/raw/master/genealogy_visuals/experiments/parents_and_evolution/evolutionrate_parents_sum_full_ratios+.png)

It may seem like the quadratic fit is bulging around 4 parents, but this is does not accurately reflect the data point there. My hypothesis is that the fit did this because the low-parent range stayed flatter for this model than the STC model, resulting the cusp of the parabola not being at ```parents = 1```. Other than this minor detail, this model seems to be qualitatively the same shape as the STC model; with a roughly quadratic drop-off.

## Experiment 3

For each test in this experiment, I created genealogies with the following parameters:

| Parameter | Value |
| --- | --- |
| Generations | 2 |
| Members per Generation | 10 |
| Trait Factors | [2,8,32] |
| Trait Mode | MTC - PROD |

This experiment is also done with a 3-trait MTC model, however this time the function for combining the trait fitnesses is ```PROD``` (product). The quadratic regression result is below.

![](https://github.com/Riib11/Assets/raw/master/genealogy_visuals/experiments/parents_and_evolution/evolutionrate_parents_prod_full_ratios+.png)

There is a significant difference here. It seems like the patterns at the low-parent range and high-parent range are the inverse of the previous two models. At low parent values the drop-off is the fastest, whereas at high parent values the drop-off is roughly flat, with a small slope comparable in magnitude to the scale of the slope of the low-parent range of Experiment 1. The plot below is done on a 100-member genealogy, so as to allow zooming up on the high-parent range.

![](https://github.com/Riib11/Assets/raw/master/genealogy_visuals/experiments/parents_and_evolution/evolutionrate_parents_prod_traits3_endrange.png)

## Analysis

- Hypothesis: SUM model and STC model roughly the same
  - Explanation: summing doesn't allow for much interaction between the trait values. 512 + (<<512) + (<<512) still is approximately 512, so 512 is effectively the only trait.
- Hypothesis: PROD model allows for trait interaction, making parent number much more important at lower parent values.
  - Explanation: 
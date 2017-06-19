# How does parent number affect evolution?

## Measurement

There are a few different ways to measure the strength of evolution in a genealogy network. The method that I focus on I call the **d0** measurement (short for _derivative of target trait abundance at generation 0_). The requirements for taking the d0 is that the genealogy have at least two different trait types available for the members to have, one of which will be the _target_ trait. The initial conditions of the genealogy will heavily influence the d0 measurement, and I suggest starting the genealogy with, perhaps, 50% one trait and 50% another (or others), and deciding on a **trait ratio** to use consistently.

To take the d0 of a genealogy, first you need to generate a plot of the percent abundance of the target trait in members among each generation's population. Lets call the target trait RED, and have one other trait available – BLUE (this will be a single-trait chromosome model). For example, in Gen0, RED might have 50% abundance, so the graph will contain point (0,0.5). Next, take an exponential regression of the resulting plot. Finally, the d0 measurement is of the derivative of this exponential regression at x=0. The code that implements this is in genealogy_inspector.py.

## Experiment 1

The d0 measurement fluctuates highly with the random processes that are involved in generating a genealogy. In order to take accurate measurements, then, I needed to take the d0 of 1000 genealogies, all created with the same parameters (in this instance, the relevant variable is parent number), and take the mean of those measurements to be the d0 for that type of genealogy. For each test, I created genealogies with the following parameters:

| Parameter | Value |
| --- | --- |
| Generations | 5 |
| Members per Generation | 100 |
| Age Factor | 0 |
| Trait Factor | 1 |
| Trait Mode | STC |

The following graph exhibits the linearly regressed and quadratically regressed relations between parent number and d0, where parent number is in the range 1-15 odds.

**Linear:**

![](https://github.com/Riib11/Assets/raw/master/genealogy_visuals/experiments/parents_and_evolution/parents_test_linear_1-15.png)

So, it seems that there is a negative linear correlation between parent number and evolutionary strength. The linear regression has a slope of -0.002933. In other words: the more parents that are needed to make members in a genealogical system, the less quickly natural selection will have the stronger traits take over the population. It seems, though, that the effect of parent number isn't _dramatic_, though it is definitely present. I have not delved yet into an exact intuition of the scale of d0 is; perhaps a 0.0029 change in d0 is extremely significant, or maybe it doesn't make that much of a difference. Of course, this is a very simplistic system, and I think that more interesting results may appear in the next experiment, when this test is done for a MTC genealogy, with different operators on the traits.
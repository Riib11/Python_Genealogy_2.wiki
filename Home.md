# introduction

Python_Genealogy is an environment for creating and analyzing genealogies that are similar to both biological systems and patent citation networks. Enacts selection using fitnesses based on age, amount of children, and various interactions of traits.

This repository supports graphical representations of the genealogies (in network format) that can be created using Graphviz (.dot) and Gephi (.csv). In general, color represents the traits of the members, but in the multi-trait chromosome genealogies, I am still working on a good form of visual representation of traits.

# example using Graphviz

Unfortunately, Graphviz can only handle around 1000 nodes and 2000 edges, but the resulting graphics are well formatted out and easy to spot trends in.

| Variable | Value |
| -------- | ----- |
| Age Factor | 0 |
| Preferential Attachment Factor | 0 |
| Trait Factor | 1 |
| Parents: 2 |
| Generations | 15 |
| Members per Generation | 15 |

![](https://github.com/Riib11/Assets/raw/master/genealogy_visuals/graphviz/a0p0t1.png)

See more detailed examples using Graphviz [here](https://github.com/Riib11/Python_Genealogy_2/wiki/Graphviz).

# example using Gephi

Gephi allows for much more flexibility in formatting style, and can handle many more nodes and edges than Graphviz. The various styles allow for interesting perspectives on the effects of different variables.

| Variable | Value |
| -------- | ----- |
| Age Factor | 2 |
| Preferential Attachment Faction | 1 |
| Trait Factor | 2  |
| Parents | 2 |
| Trait Ratio | 1.5 |
| Generations | 100 |
| Members per Generation | 50 |

![](https://raw.githubusercontent.com/Riib11/Assets/master/genealogy_visuals/gephi/DisplayTest2_FR.png)
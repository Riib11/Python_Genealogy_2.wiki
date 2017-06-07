# introduction

Python_Genealogy is an environment for creating and analyzing genealogies that are similar to a biological systems. Enacts selection using fitnesses based on age, amount of children, and various interactions of traits.

This repository supports graphical representations of the genealogies (in network format) that can be created using Graphviz (.dot) and Gephi (.csv). In general, color represents the traits of the members, but in the multi-trait chromosome genealogies, I am still working on a good form of visual representation of traits.

# examples using Graphviz

Unfortunately, Graphviz can only handle around 1000 nodes and 2000 edges, but the resulting graphics are well formatted out and easy to spot trends in. There are three affecting factors in the next three examples – Age, Preferential  Attachment, and Trait – together that calculate the value of each potential parent, when parents are chosen. Each member has 2 parents for these trials.

Age Factor: 0
Preferencial Attachement Factor: 0
Trait Factor: 1
![](https://github.com/Riib11/Assets/raw/master/genealogy_visuals/graphviz/a0p0t1.png)

Age Factor: 3
Preferencial Attachement Factor: 2
Trait Factor: 1
![](https://github.com/Riib11/Assets/raw/master/genealogy_visuals/graphviz/a3p2t1.png)

Age Factor: 2
Preferencial Attachement Factor: 3
Trait Factor: 1
![](https://github.com/Riib11/Assets/raw/master/genealogy_visuals/graphviz/a2p3t1.png)
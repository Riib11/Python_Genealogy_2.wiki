# how to create a genealogy

The method that my genealogy is constructed with was inspired from a mix of patent citation networks and basic evolutionary biology. There are a few different modeling methods that are included in the repository (the main split being between single- and multi-trait chromosomes), but the following outline should give a general idea that applies to all models, and necessarily omits some details.

## important objects
* **Genealogy:** This singleton object stores the members and is passed all the parameters needed for customizing the genealogy. The Genealogy also runs the creation process and contains all methods for getting/adding/setting information among/to the members.
* **Member:** Each member stores a few important values:
    * _children_ (array of children ID's)
    * _trait value_ (int or bool[]) // for single-trait and multi-trait chromosomes respectively
    * _fitness_ (double)
* **Parameters:** There are several important parameters taken into account in making a genealogy:
    * **generations** (int)
    * **parents** (int)
    * **generation sizes function** (function(generation_index))
    * **age factor** or **a** (double)
    * **preferential attachment factor** or **p** (double)
    * **trait factor** (double) // importance of trait in choosing parents
    * **trait weights** or **trait ratio** (double[] or double) // relative fitnesses of traits
    * **balanced** or **initial counts** (int[]) // designates how to distribute traits in Gen0
    * **fitness equation** (function (age, children ,traits))

The fitness equation I used is:

`fitness(member) = age^age_factor + children^preferential_attachment_factor + traitFitness(trait_value)^trait_factor`

where **age**, **children** and **trait value** correspond to the values in the given **member**.

The traitFitness(trait_value) varies between the single-trait and multi-trait chromosome models. The single-trait model has preassigned fitnesses of each possible trait value. The multi-trait model has preassigned fitness values for each possible trait (a member has a boolean[] that has true in the indexes that the member has the corresponding trait) and a variable operator _trait_operator_ when calculating the total fitness resulting from a combination of traits. In my models I have used addition and multiplication as operators.

## steps
1. Create Gen0 with a number of blank members determined by the **generation sizes function**. Blank members have all of their _trait values_ null, their _fitness_=0, and their _children_ an empty array.
2. Fill Gen0's traits according to the **initial counts**/**balanced** distribution of traits.
3. Update the fitnesses for each member in Gen0 according to the **fitness equation**.
3. Create Gen1 with a numbe of blank members determine by the **generation sizes function** (the same settings for blank members as in step 1). 
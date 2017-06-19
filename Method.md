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
    * **trait mode** (single trait or multi trait chromosomes (STC or MTC))

The fitness equation I used is:

`fitness(member) = age^age_factor + children^preferential_attachment_factor + traitFitness(trait_value)^trait_factor`

where **age**, **children** and **trait value** correspond to the values in the given **member**.

The `traitFitness(trait_value)` varies between the single-trait and multi-trait chromosome models. The single-trait model has preassigned fitnesses of each possible trait value. The multi-trait model has preassigned fitness values for each possible trait (a member has a boolean[] that has true in the indecies that the member has the corresponding trait) and a variable operator _trait_operator_ when calculating the total fitness resulting from a combination of traits. In my models I have used addition and multiplication as operators.

## genealogy creation steps
| Step Name  | Step Description |
| ---- | ------------ |
| 1. Gen0 | Create Gen0 with a number of blank members determined by the **generation sizes function**. Blank members have all of their _trait values_ null, their _fitness_=0, and their _children_ an empty array.
| 2. Fill Gen0 | Fill Gen0's traits according to the **initial counts**/**balanced** distribution of traits.
| 3. Fitness Update | Update the fitnesses for each member in Gen0 according to the **fitness equation**.
| 4. Gen1 | Create Gen1 with a number of blank members determine by the **generation sizes function** (the same settings for blank members as in step 1).
| 5. Create Relations | For each member in Gen1, choose **parents** number of different members selected from all the generations before Gen1, and weight this choice by the fitnesses of those members.
| 6. Inherit Traits | Once all parents have been assigned, each member randomly inherits traits from their parents' collective 'trait pool.' For a single trait model, the trait value of the parents are pushed into an array (multiple copies of a trait allow for a higher probability of that trait getting chosen), and one is randomly selected to be the inherited trait. For a multi-trait model, there same process ensues, but with an independent trait pool for each trait.
| 7. Fitness Update | Update the fitnesses for all members in the genealogy. This step importantly comes after the termination of the Create Relations step, for the change in **children** that the chosen parents experience should not affect their chance to obtain other possible children in that same generations' round of relation creating. | 
| 8. Lather, Rinse, Repeat | Repeat steps 4-7 for as many **generations** as specified, where 'Gen1' is replaced by 'GenX' and X is the current generation of that instance of the step. |
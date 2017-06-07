# how to create a genealogy

The method that my genealogy is constructed with was inspired from a mix of patent citation networks and basic evolutionary biology. There are a few different modeling methods that are included in the repository (the main split being between single- and multi-trait chromosomes), but the following outline should give a general idea that applies to all models, and necessarily omits some details.

## important objects
* **Genealogy:** This singleton object stores the members and is passed all the parameters needed for customizing the genealogy. The Genealogy also runs the creation process and contains all methods for getting/adding/setting information among/to the members.
* **Member:** Each member stores a few important values:
    * _children_ (array of children ID's)
    * _trait value(s)_ (bool[] or int)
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
* ****

## steps
1. **Create Gen0** with a given number of blank members. Blank members have all of their _trait values_ null, their _fitness_=0, and their _children_ an empty array.
2. __**Fill Gen0**__'s traits according to the **initial counts**/**balanced** distribution of traits. 
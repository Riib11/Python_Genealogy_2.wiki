# how to create a genealogy

The method that my genealogy is constructed with was inspired from a mix of patent citation networks and basic evolutionary biology. There are a few different modeling methods that are included in the repository (the main split being between single- and multi-trait chromosomes), but the following outline should give a general idea that applies to all models, and necessarily omits some details.

## important objects
* **Genealogy:** This singleton object stores the members and is passed all the parameters needed for customizing the genealogy. The Genealogy also runs the creation process and contains all methods for getting/adding/setting information among/to the members.
* **Member:** Each member stores a few important values:
    * _children_ (array of children ID's)
    * _trait value(s)_ (bool[] or int)
    * _fitness_ (double)
* **Parameters:** There are several important parameters taken into account in making a genealogy:
    * _generations_ (int)
    * _parents_ (int)
    * _generation sizes function_ (function(generation_index))
    * age factor (double) // abbreviated **a**
    * preferential attachment  factor (double)
* ****

## steps
1. **Create Gen0** with a given number of blank members. Blank members have all of their trait values set to null, their fitness=0, and their children is an empty array.
2. **Fill Gen0** according to a given distribution of traits for Gen0. 
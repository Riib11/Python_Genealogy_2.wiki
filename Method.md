# how to create a genealogy

The method that my genealogy is constructed with was inspired from a mix of patent citation networks and basic evolutionary biology. There are a few different modeling methods that are included in the repository (the main split being between single- and multi-trait chromosomes), but the following outline should give a general idea that applies to all models, and necessarily omits some details.

## important objects
* **Genealogy:** This object stores the members and is passed all the parameters needed for customizing the genealogy. The Genealogy also runs the creation process and contains all methods for getting/adding/setting information among/to the members.
* **Member:** Each member stores a few important values:
    * _children_
    * _trait value(s)_
    * most recent _fitness_
* ****

## steps
1. Create Gen0 with a given number of blank members.
# Description 

The `InitialMember` class composes the initial population of the algorithm. These differ in that they have to encode the first genomes into binary strings for the crossover functions of the [Reproduction](https://github.com/kimdir/GeneticAlgorithm/wiki/Reproduction) phase to create child members for new generations.

# Hierarchy
+ Parent Classes
    + [Member](https://github.com/kimdir/GeneticAlgorithm/wiki/Member)
+ Children Classes
    + None

+ Called By:  
    + MemberFactory

# Class Attributes  
+ *Inhereits `Member` attributes*

# Class Functions  
+ `__init__()`: Initialization function. Uses the `Member` initialization function as its .
+ `binaryEncode (value)`: Encodes the genome of the member into a binary string.


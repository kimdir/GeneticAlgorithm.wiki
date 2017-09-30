# Description 

The `InitialMember` class composes the non-initial population of the algorithm. These differ in that their genomes are determined by crossover from parent members, and thus have to decode their genome into the correct design variables prior to [Evaluation](https://github.com/kimdir/GeneticAlgorithm/wiki/Evaluation).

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
+ `readGenome(self)`: Iterates through components found in the `ComponentManager` and sends them to `readChromosome`
+ `readChromosome(target)`: Iterates through the genome of a component and reads the binary into the proper design variables of the component (chromosome).
+ `binaryDecode(value)`: Decodes the genome of the member from a binary string into an integer value.


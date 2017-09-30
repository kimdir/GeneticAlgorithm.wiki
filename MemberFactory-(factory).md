# Description 

The `MemberFactory` class is tasked with the creation of new members, either through [Initialization](https://github.com/kimdir/GeneticAlgorithm/wiki/Initialization) or [Reproduction](https://github.com/kimdir/GeneticAlgorithm/wiki/Reproduction). The class tracks the count of total members produced via the `memberID` attribute.

# Hierarchy
+ Parent Classes
    + None
+ Children Classes
    + None
+ Called By:  
    + [Breeder](https://github.com/kimdir/GeneticAlgorithm/wiki/Breeder-(class))
+ Stored in:
    + [Breeder](https://github.com/kimdir/GeneticAlgorithm/wiki/Breeder-(class))

# Class Attributes  
+ Class Variables 
    + `memberID`: *Integer* - Class variable used to mark new members as individual.   

# Class Functions  
+ `__init__(self)`: Passed initialization function. No special setup method.
+ `newMember(memType)`: Creates a new object of either [`InitialMember`](https://github.com/kimdir/GeneticAlgorithm/wiki/InitialMember-(class)) or [`ChildMember`](https://github.com/kimdir/GeneticAlgorithm/wiki/ChildMember-(class)) type based on the passed `memType` value.

# Description 

The `FileManager` class performs i/o operations for the algorithm. Imported files are brought in through the FileManager and writing to external files is performed through FileManager functions.

# Hierarchy
+ Parent Classes
    + None
+ Children Classes
    + None
+ Called By:  
    + [GeneticAlgorithm](https://github.com/kimdir/GeneticAlgorithm/wiki/GeneticAlgorithm-(manager))
+ Stored in:
    + [GeneticAlgorithm](https://github.com/kimdir/GeneticAlgorithm/wiki/GeneticAlgorithm-(manager))

# Class Attributes  
+ Age Evaluation Variables
    + `components_location`: *String* - The file location of the design components (chromosomes).   

# Class Functions  
+ `__init__(self)`: Initialization function.
+ `inputComponents(target)`: Loads information from the component files into the algorithm.
+ `outputGenStats()`: **--NOT IMPLEMENTED--** Exports the generation information to an external file.

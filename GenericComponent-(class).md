# Description 

The `Member` class is the parent class for any population member in the algorithm. Objects of this class are stored in the PopulationManager class.

# Hierarchy
+ Parent Classes
    + None
+ Children Classes
    + InitialMember  
    + ChildMember  

+ Called By:  
    + MemberFactory

# Class Attributes  
+ Evaluation  
    + `mass`: *Float* - The age of a member. Used in Validity.   
    + `cost`: *Float* - Fitness value determined by Evaluation. Used in Selection.  
    + `viable`: *Bool* - Used to uniquely identify individual members.  

+ Genetics
    + `design_variables`: `[DesVarManager](https://github.com/kimdir/GeneticAlgorithm/wiki/DesVarManager-(manager))`- Manager that holds individual components of the design.  
    + `calculated_variables`: `[CalcVarManager](https://github.com/kimdir/GeneticAlgorithm/wiki/CalcVarManager-(manager))` - Manager that holds component assemblies of the design.
    + `stress_variables`: `[StressVarManager](https://github.com/kimdir/GeneticAlgorithm/wiki/StressVarManager-(manager))`- Manager that holds individual components of the design.  
    + `misc_variables`: `[MiscVarManager](https://github.com/kimdir/GeneticAlgorithm/wiki/MiscVarManager-(manager))` - Manager that holds component assemblies of the design.
    + `chromosome`: *Array*- Array that holds the binary code of the component.  

+ Identifiers
    + Component Type  
        + `bin_place`: *Integer* - Defines bit depth of binary encoding. Used in Initialization and Reproduction.
        + `bin_place`: *Integer* - Defines bit depth of binary encoding. Used in Initialization and Reproduction.
        + `bin_place`: *Integer* - Defines bit depth of binary encoding. Used in Initialization and Reproduction.

        + `bin_place`: *Integer* - Defines bit depth of binary encoding. Used in Initialization and Reproduction.
        + `bin_place`: *Integer* - Defines bit depth of binary encoding. Used in Initialization and Reproduction.
        + `bin_place`: *Integer* - Defines bit depth of binary encoding. Used in Initialization and Reproduction.
        + `bin_place`: *Integer* - Defines bit depth of binary encoding. Used in Initialization and Reproduction.
# Class Functions  
+ `__init__(self,memID)`: Initialization function.
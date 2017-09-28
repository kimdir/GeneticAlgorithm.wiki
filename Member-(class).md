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
+ Member Variables  
    + `age`: *Integer* - The age of a member. Used in Validity.   
    + `fitness`: *Float* - Fitness value determined by Evaluation. Used in Selection.  
    + `memID`: *Integer* - Used to uniquely identify individual members.  
    + `breed_chance`: *Float* - Fractional value determining how likely a member is to be picked. Used in Selection.  
    + `isViable`: *Boolean* - Flag determined by Evaluation. if a member design is invalid. Used in Validity
    + `isEvaluated`: *Boolean* - Flag indicating if a member has been evaluated. Used in Evaluation.
+ Managers
    + `components`: `ComponentManager()`- Manager that holds individual components of the design.  
    + `assemblies`: `AssemblyManager()` - Manager that holds component assemblies of the design.
+ Utility Variables  
    + `bin_place`: *Integer* - Defines bit depth of binary encoding. Used in Initialization and Reproduction.

# Class Functions  
+ `__init__(self,memID)`: Initialization function. Takes in the member ID for assignment.
+ `attributeList(target)`: Returns the list of attributes of a class.
# Description 

The `GenericStructure` class identifies a component as a structural member and associates it with an appropriate Factor of Safety.

# Hierarchy
+ Parent Classes
    + [`GenericComponent`](https://github.com/kimdir/GeneticAlgorithm/wiki/GenericComponent-(class))
+ Children Classes
    + [Design Component](https://github.com/kimdir/GeneticAlgorithm/wiki/Design-Components)
+ Called By:  
    + **FIND CALLING FUNCTIONS**

# Class Attributes  
+ Member Variables  
    + `maxStress`: *Float* - Maximum stress as determined by the [`StressEvaluator`](https://github.com/kimdir/GeneticAlgorithm/wiki/StressEvaluator-(class))  
    + `maxDeflection`: *Float* - Maximum deflection as determined by the [`StrainEvaluator`](https://github.com/kimdir/GeneticAlgorithm/wiki/StrainEvaluator-(class)).  
    + `FoS`: *Float* - Identifies the minimum Factor of Safety (FoS) that a component has.  
    + `isStructure`: *Boolean* - Flag indicating the component is a structural member.

# Class Functions  
+ `__init__(self)`: Initialization function.
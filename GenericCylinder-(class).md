# Description 

The `GenericCylinder` class describes components that are included in the hydraulic system. This class adds the components to the [`FluidsEvaluator`](https://github.com/kimdir/GeneticAlgorithm/wiki/FluidsEvaluator-(class)) queue and indicates the component has pressure stresses in the [`StressEvaluator`](https://github.com/kimdir/GeneticAlgorithm/wiki/StressEvaluator-(class))

# Hierarchy
+ Parent Classes
    + [`GenericComponent`](https://github.com/kimdir/GeneticAlgorithm/wiki/GenericComponent-(class))
+ Children Classes
    + [Design Components](https://github.com/kimdir/GeneticAlgorithm/wiki/Design-Components)   

+ Called By:  
    + **FIND CALLING FUNCTIONS**

# Class Attributes  
+ Member Variables  
    + Inherits variables from parents.
    + `movementType`: *String* - Descriptor for the implementation of the motion caused by the component.
    + `maxForce`: *Float* - Calculated maximum force of the component from the FluidsEvaluator and DynamicsEvaluator.
    + `isCylinder`: *Boolean* - Sets the GenericComponent flag to true.

# Class Functions  
+ `__init__(self)`: Initialization function. 
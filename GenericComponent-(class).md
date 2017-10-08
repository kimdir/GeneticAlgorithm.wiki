# Description 

The `GenericComponent` class is the parent class to all components, and it includes the common data required for all components.

# Hierarchy
+ Parent Classes
    + None
+ Children Classes
    + [GenericCylinder](https://github.com/kimdir/GeneticAlgorithm/wiki/GenericCylinder-(class))  
    + [GenericStructure](https://github.com/kimdir/GeneticAlgorithm/wiki/GenericStructure-(class)) 
    + [GenericFastener](https://github.com/kimdir/GeneticAlgorithm/wiki/GenericFastener-(class)) 

+ Called By:  
    + [Member](https://github.com/kimdir/GeneticAlgorithm/wiki/Member-(class)) 

# Class Attributes  
+ Evaluation  
    + `mass`: *Float* - Calculated mass of the component for use by the [`MassEvaluator`](https://github.com/kimdir/GeneticAlgorithm/wiki/MassEvaluator-(class))  
    + `cost`: *Float* - Calculated cost of the component. Used by [`CostEvaluator`](https://github.com/kimdir/GeneticAlgorithm/wiki/CostEvaluator-(class))
    + `viable`: *Bool* - Flag used to remove invalid designs during [Verification](https://github.com/kimdir/GeneticAlgorithm/wiki/Verification)

+ Genetics
    + `design_variables`: [`DesVarManager`](https://github.com/kimdir/GeneticAlgorithm/wiki/DesVarManager-(manager))- Manager that holds distinct design parameters related to the component.  
    + `calculated_variables`: [`CalcVarManager`](https://github.com/kimdir/GeneticAlgorithm/wiki/CalcVarManager-(manager)) - Manager that holds calculations and calculated variables of the design.
    + `stress_variables`: [`StressVarManager`](https://github.com/kimdir/GeneticAlgorithm/wiki/StressVarManager-(manager))- Manager that holds stress-related variables of the design.  
    + `misc_variables`: [`MiscVarManager`](https://github.com/kimdir/GeneticAlgorithm/wiki/MiscVarManager-(manager)) - Manager that holds miscellaneous variables related to the design.
    + `chromosome`: *Array*- Array that holds the binary code of the component.  

+ Identifiers
    + Type  
        + `isCylinder`: *Boolean* - Identifies the component as part of the hydraulic cylinder system.
        + `isStructural`: *Boolean* - Identifies the component as a load-bearing member.
        + `isFastener`: *Boolean* - Identifies the component as part of the fasteners used for the design.
    + Location
        + `isProximal`: *Boolean* - Identifies the component as Proximal.
        + `isDistal`: *Boolean* - Identifies the component as Distal.
        + `isLateral`: *Boolean* - Identifies the component as Lateral.
        + `isMedial`: *Boolean* - Identifies the component as Medial.
        + `isAnterior`: *Boolean* - Identifies the component as Anterior.
        + `isPosterior`: *Boolean* - Identifies the component as Posterior.
    + Stress  
        + `hasAxial`: *Boolean* - Flag for evaluating Axial stresses.
        + `hasShear`: *Boolean* - Flag for evaluating Shear stresses.
        + `hasBending`: *Boolean* - Flag for evaluating Bending stresses.
        + `hasTorsion`: *Boolean* - Flag for evaluating Torsion stresses.
        + `hasBuckling`: *Boolean* - Flag for evaluating Buckling stresses.
        + `hasContact`: *Boolean* - Flag for evaluating Contact stresses.
        + `hasPressure`: *Boolean* - Flag for evaluating Pressure stresses.

# Class Functions  
+ `__init__(self)`: Initialization function.
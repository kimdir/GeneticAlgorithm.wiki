# Description --NOT IMPLEMENTED--

The `StressEvaluator` class calculates and evaluates stresses in designs, checking for invalid designs. Fitness maxes out near the Factor of Safety (FoS) assigned in the code, is marked invalid if below the FoS and drops off as the design moves away from the FoS.

# Hierarchy
+ Parent Classes
    + [Evaluator](https://github.com/kimdir/GeneticAlgorithm/wiki/Evaluator-(class))
+ Children Classes
    + None
+ Called By:  
    + [EvaluationManager](https://github.com/kimdir/GeneticAlgorithm/wiki/EvaluationManager-(manager))
+ Stored in:
    + [EvaluationManager](https://github.com/kimdir/GeneticAlgorithm/wiki/EvaluationManager-(manager))

# Class Attributes  
+ Stress Evaluation Variables
    + `FoS`: *Float* - The Factor of Safety for components being analyzed. 

# Class Functions  
+ `__init__(self)`: Initialization of Age Evaluation variables.
+ `axial(self,target)`: Evaluates axial stresses in components.
+ `shear(self,target)`: Evaluates shear stresses in components.
+ `bending(self,target)`: Evaluates bending stresses in components.
+ `torsion(self,target)`: Evaluates torsional stresses in components.
+ `buckling(self,target)`: Evaluates buckling stresses in components.
+ `pressure(self,target)`: Evaluates pressure stresses in components.
+ `contact(self,target)`: Evaluates contact stresses in components.

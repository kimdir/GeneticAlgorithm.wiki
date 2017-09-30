# Description 

The `Evaluator` class is the parent class for all Evaluators. It is used to modify all Evaluators at once.

# Hierarchy
+ Parent Classes
    + None
+ Children Classes
    + [AgeEvaluator](https://github.com/kimdir/GeneticAlgorithm/wiki/AgeEvaluator-(class))
    + [CostEvaluator](https://github.com/kimdir/GeneticAlgorithm/wiki/CostEvaluator-(class))
    + [DynamicsEvaluator](https://github.com/kimdir/GeneticAlgorithm/wiki/DynamicsEvaluator-(class))
    + [FitnessEvaluator](https://github.com/kimdir/GeneticAlgorithm/wiki/FitnessEvaluator-(class))
    + [FluidsEvaluator](https://github.com/kimdir/GeneticAlgorithm/wiki/FluidsEvaluator-(class))
    + [MassEvaluator](https://github.com/kimdir/GeneticAlgorithm/wiki/MassEvaluator-(class))
    + [StressEvaluator](https://github.com/kimdir/GeneticAlgorithm/wiki/StressEvaluator-(class))
    + [StrainEvaluator](https://github.com/kimdir/GeneticAlgorithm/wiki/StrainEvaluator-(class))
+ Called By:  
    + Population Manager
+ Stored in:
    + Population Manager

# Class Attributes  
+ Class Variable
    + `evaluated_fitness`: *Float* - The base modifier for population growth requirements.   

# Class Functions  
+ `__init__(self)`: Initialization function. Sets up the parent variable.

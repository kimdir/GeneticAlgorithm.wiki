# Description 

The `EvaluatorManager` class manages the Evaluators, allowing single calls to cycle through all Evaluators.

# Hierarchy
+ Parent Classes
    + None
+ Children Classes
    + None
+ Called By:  
    + [PopulationManager](https://github.com/kimdir/GeneticAlgorithm/wiki/PopulationManager-(manager))
+ Stored in:
    + [PopulationManager](https://github.com/kimdir/GeneticAlgorithm/wiki/PopulationManager-(manager))

# Class Attributes  
+ Age Evaluation Variables
    + `Age`: [`AgeEvaluator`](https://github.com/kimdir/GeneticAlgorithm/wiki/AgeEvaluator - (class)) - Evaluator that checks member age for validation.
    + `Cost`: [`CostEvaluator`](https://github.com/kimdir/GeneticAlgorithm/wiki/CostEvaluator - (class)) - Evaluator that assigns fitness based on design cost.
    + `Dynamics`: [`DynamicsEvaluator`](https://github.com/kimdir/GeneticAlgorithm/wiki/DynamicsEvaluator - (class)) - Evaluator that checks design dynamics. More human-like movement receives higher fitness values.
    + `Fitness`: [`FitnessEvaluator`](https://github.com/kimdir/GeneticAlgorithm/wiki/FitnessEvaluator - (class)) - Evaluator that checks member fitness against a moving threshold.
    + `Fluids`: [`FluidsEvaluator`](https://github.com/kimdir/GeneticAlgorithm/wiki/FluidsEvaluator - (class)) - Evaluator that checks design fluid dynamics, assigning higher fitness to more efficient systems.
    + `Mass`: [`MassEvaluator`](https://github.com/kimdir/GeneticAlgorithm/wiki/MassEvaluator - (class)) - Evaluator that assigns fitness to components based on mass. Lower mass increases fitness.
    + `Strain`: [`StrainEvaluator`](https://github.com/kimdir/GeneticAlgorithm/wiki/StrainEvaluator - (class)) - Evaluator that checks design strains for validation.
    + `Age`: [`StressEvaluator`](https://github.com/kimdir/GeneticAlgorithm/wiki/AgeEvaluator - (class)) - Evaluator that calculates and checks stresses in design for safety. Designs closer to the Factor of Safety receive higher fitness.

# Class Functions  
+ `__init__(self)`: Initialization of Age Evaluation variables.
+ `evaluate(self,target)`: Calls the `evaluate` functions for each Evaluator in the `EvaluationManager` for a component.

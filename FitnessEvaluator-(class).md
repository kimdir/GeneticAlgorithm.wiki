# Description 

The `FitnessEvaluator` class checks the fitness value of a member against a rising threshold to prevent stagnation of the population.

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
+ Fitness Evaluation Variables
    + `threshold_mod`: *Float* - Modifier that adjusts the fitness threshold based on the max fitness of the population.   
    + `threshold_offset`: *Float* - Number of generations before this Evaluator begins checking members.  

# Class Functions  
+ `__init__(self)`: Initialization of Fitness Evaluation variables.
+ `evaluate(self,target)`: Calculates the fitness threshold and evaluates members against the threshold.

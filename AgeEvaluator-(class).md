# Description 

The `AgeEvaluator` class checks the age of members to determine if a member should 'die of old age'. This is done as a result of keeping members from previous generations in the roster for new generations.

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
+ Age Evaluation Variables
    + `age_threshold`: *Float* - The threshold by which a member begins developing a chance to die by age.   
    + `death_mod`: *Float* - Modifier for determining age-death chance.  

# Class Functions  
+ `__init__(self)`: Initialization of Age Evaluation variables.
+ `evaluate(self,target)`: Evaluates age-death chance of members.

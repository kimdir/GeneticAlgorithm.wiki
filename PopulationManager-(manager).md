# Description 

The `PopulationManager` class manages the whole roster of the population of a genetic algorithm run. This includes tracking all members and executing evaluations, selections, and reproductions as per the [Process](https://github.com/kimdir/GeneticAlgorithm/wiki/Process-Overview) described.

# Hierarchy
+ Parent Classes
    + None
+ Children Classes 
    + None
+ Called By:  
    + [`GeneticAlgorithm`](https://github.com/kimdir/GeneticAlgorithm/wiki/GeneticAlgorithm)

# Class Attributes  
+ Member Variables  
    + `pop_list`: *Array* - Roster containing all [`Member`](https://github.com/kimdir/GeneticAlgorithm/wiki/Member-(class)) objects that comprise the total population used for the algorithm.
    + `initial_population`: *Integer* - Initial size of the population, used in the [Initialization](https://github.com/kimdir/GeneticAlgorithm/wiki/Initialization) phase of the algorithm.
+ Managers
    + `Breeder`: [`Breeder`](https://github.com/kimdir/GeneticAlgorithm/wiki/Breeder-(class)) - Manager in charge of functions related to the [`Selection`](https://github.com/kimdir/GeneticAlgorithm/wiki/Selection) and  [`Reproduction`](https://github.com/kimdir/GeneticAlgorithm/wiki/Reproduction) phases.
    + `StatManager`: [`StatisticsManager`](https://github.com/kimdir/GeneticAlgorithm/wiki/StatisticsManager-(manager)) - Manager containing the functions and data related to the statistics of the population.
    + `EvalManager`: [`EvaluatorManager`](https://github.com/kimdir/GeneticAlgorithm/wiki/EvaluatorManager-(manager)) - Contains the different Evaluators for executing the [Evaluation](https://github.com/kimdir/GeneticAlgorithm/wiki/Evaluation) phase of the algorithm.

# Class Functions  
+ `__init__(self)`: Initialization function.
+ `refreshPopList(self)`: Refreshes the population roster to remove dead members from the array.
+ `newGeneration(self)`: Creates a new generation for the next iteration of the algorithm, restarting the [Process](https://github.com/kimdir/GeneticAlgorithm/wiki/Process-Overview).
+ `startup`: Function that performs the [`Initialization`](https://github.com/kimdir/GeneticAlgorithm/wiki/Initialization) phase of the algorithm, which generates the first generation for the algorithm.
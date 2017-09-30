# Description 

The `Breeder` class is responsible for managing population growth requirements, assigning breeding chances to different members, matching parents for breeding, then creating new child members from matched parents.
# Hierarchy
+ Parent Classes
    + None
+ Children Classes
    + None
+ Called By:  
    + Population Manager
+ Stored in:
    + Population Manager

# Class Attributes  
+ Population Requirement Variables 
    + `base_mod`: *Float* - The base modifier for population growth requirements.   
    + `cycle_mod`: *Float* - Modifier based on random `sin()` values.  
    + `pop_mod`: *Float* - Modifier based on population size.  
    + `growth_mod`: *Float* - Total modifier calculated as the product of base, cycle, and pop mods.  
    + `growth_rate`: *Float* - Modifier multiplied by the previous generation's population to determine next generation population requirements.
+ Breeding Thresholds
    + `crossover_thresh`: *Float*- Threshold for determining if a randomly generated number will make a crossover occur.  
    + `mutate_thresh`: *Float* - Threshold for determining if a randomly generated number will make a mutation occur.
+ Factories  
    + `MemberFactory`: `MemberFactory()` - Factory that produces new members of the population.

# Class Functions  
+ `__init__(self,memID)`: Initialization function. Sets up initial values for population requirement mods, thresholds for breeding and initializes the `MemberFactory()`.
+ `refreshMods(self,StatManager)`: Updates population requirement mods based on current generation information and randomization.
+ `qualify(PopManager)`: Assigns breeding chances to all members based on total fitness supplied from `StatManager()`.
+ `match(roulette_list)`: Roulette-selects and returns members from the roulette list and ensures parents are not the same.
+ `mate(self,parent1,parent2)`: Produces new members based on parents determined by `match` function.
+ `mutate(chromosome)`: Checks chromosomes to see if mutation occurs within the genome of new members.
+ `breed(self,PopManager)`: Executes [Selection](https://github.com/kimdir/GeneticAlgorithm/wiki/Selection) and [Reproduction](https://github.com/kimdir/GeneticAlgorithm/wiki/Reproduction) processes to produce new members for the population.
+ `startup(self)`: Generates members during [Initialization](https://github.com/kimdir/GeneticAlgorithm/wiki/Initialization).
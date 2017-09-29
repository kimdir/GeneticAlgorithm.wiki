![Process Overview Flowchart](https://github.com/kimdir/GeneticAlgorithm/blob/Refactoring/Genetic%20Algorithm%20Process)

# Overview
This process cycles through five phases following a path as shown above. The first loop is formed by Initiation -> Evaluation -> Validation, repeated until the initial generation is completely valid. Then the process cycles through Selection -> Reproduction -> Evaluation -> Validation until the desired number of generations has passed or design goals have been met.

## [Initiation](https://github.com/kimdir/GeneticAlgorithm/wiki/Initiation)
This is the starting point of the algorithm. Members are randomly generated and populate the roster until full. If not all members are valid after Validation, generates new replacement members to refill the invalid population.

## [Evaluation](https://github.com/kimdir/GeneticAlgorithm/wiki/Evaluation)
Examines each member as per criteria defined in the Evaluator classes and assigns a fitness value as well as flagging invalid members for removal.

## [Validation](https://github.com/kimdir/GeneticAlgorithm/wiki/Validation)
Checks each member for invalid flags and counts the number of members to be removed, which is then passed to the next phase (Initiation or Selection).

## [Selection](https://github.com/kimdir/GeneticAlgorithm/wiki/Selection)
Takes the total fitness of the population, assigns weighted breeding chances to each member, then selects enough pairs for Reproduction to satisfy population growth requirements.

## [Reproduction](https://github.com/kimdir/GeneticAlgorithm/wiki/Reproduction)
Generates new members of the population based on genetic crossover. Members are created in pairs of two with crossover occurring so as to prevent parental cloning. Cycles back to Evaluation after member generation.
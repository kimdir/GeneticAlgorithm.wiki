# Phase Description
This is the final phase in a generation of members. This phase takes selected member pairs, finds a crossover point for the genome (design variables) for each chromosome (component) of both members and swaps the data. Checks for mutations and implements them, then outputs the new members. The process for one pair is listed below:

# Step One: Generate new children members
To begin, a set of `ChildMember` objects are created with the genomes of the parents. These are effectively clones in the state they exist in currently. Each member has a binary genome for each component of the design, which stores values for all the design variables for each component.

# Step Two: Determine genome crossover
Using random number selection and omitting the first and last positions so as to prevent a `ChildMember` from remaining a clone, a position is found within the string of binary to swap all following values with the other child's genome. This results in a new genome for both children that should be unique from the parents. 

# Step Three: Check for mutation
Each child's genome is ran through a mutation checker that decides if a mutation occurs at any locations within the new genome. These can be inversions (1 becomes 0, 0 becomes 1) or transpositions (a segment moves from one location to another). These serve to prevent local maxima from dominating the algorithm's results.

# Step Four: Add children to the population
Each new `ChildMember` is added to the roster in the `PopulationManager` for the next generation. Stats are collected once all new members have been added by the `StatManager` located within the `PopulationManager`, and the generation counter is incremented once before cycling back to Evaluation.


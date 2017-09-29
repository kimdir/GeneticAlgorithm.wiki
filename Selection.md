# Phase Description
This phase takes the number of removed members from the Validation phase and selects enough members to grow the population to compensate for the loss. Selection is performed by roulette selection, using the weighted fitness values as the reproduction chance.

# Step One: Calculate member breed chance
The `breed_chance` for a member is determined by summing all the fitness values across the entire population and then dividing the member's fitness value by the total fitness value. This makes more fit members more likely to reproduce. Once the members have their breeding chance, a roster is compiled with each member assigned to a range of numbers with a width the size of their `breed_chance` value. This roster starts at 0 and ends at 1.

# Step Two: Select members for breeding
Roulette selection takes a random number between 0 and 1, finds the member whose range encompasses the randomly generated number and select that member as the first member. A second number is generated, the member picked, and then the second member is checked that it is not the same member as the first. If it is, a new number is generated and the selection repeats. 

# Step Three: Repeat until population growth criteria is met
The selection accumulates pairs until the resulting population growth meets or exceeds the mandated population growth from the Validation step. Each breeding pair gives two offspring, so the mandated population growth is either met or exceeded by one.
# Phase Description
The Initialization phase of the algorithm builds the first population of members to be used in the algorithm. This phase is unique in that it contains the Evaluation and Validation phases to check that the first population is a valid starting generation.

# Step One: Generate a Population
The algorithm first creates a `PopulationManager` with a `MemberFactory` that is used to store the members and population historical information over the course of the algorithm. Based on the `initial_population` setting in `PopulationManager`, the `MemberFactory`generates `Member` objects to the count initial population setting. These `Member` objects are built around input files that are specific to the design being optimized. All design values are randomly generated within bounds determined by the `bin_place` setting in the `Member` class. 

# Step Two: Validate the initial Population
The newly generated population is then put through the Evaluation and Validation processes to ensure that the whole initial population is valid for analysis. Members that do not pass Validation are eliminated and replaced by the `MemberFactory` on a case-by-case process. Depending on starting conditions, this segment can take some time to complete.

# Step Three: Begin Algorithm
Once the entire initial population has been validated, the algorithm moves to the Selection phase and begins normal cycling. 
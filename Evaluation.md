# Phase Description
The Evaluation phase examines each member of the population to determine the total fitness of the design that the member represents. Fitness is the sum of all Evaluator responses, and thus the functions for fitness need to be tuned to the proper weighting of each factor. The process for evaluating a single member is given below:

# Step One: Check for Previous Evaluation
As each member does not change in and of itself, each member can be evaluated only once in order to save computing time. If a member has already undergone Evaluation, this step will see the `isEvaluated` flag set to `True` and will bypass the full Evaluation process for that member.

# Step Two: Evaluate Member for Fitness
Once it has been determined that the member has not been evaluated previously, the member is then passed through each Evaluator, which has the ability to add to the total Fitness of a member and potentially has the ability to change the `isValid` flag to `False`, which will trigger removal in the Validation phase. 

## Stress Evaluator
This evaluates the stresses in a design, looking for any that fail to meet necessary standards.  
## Strain Evaluator
This evaluates strain based on material and stresses as calculated in the Stress Evaluator.
## Mass Evaluator
This determines the mass of the components of a design using the design parameters and material properties.
## Cost Evaluator
This calculates the cost of a design based off of material prices, manufacturing methods and mass of the design.
## Dynamics Evaluator
The dynamics of a design are evaluated and compared to required minimum/maximum values for the implementation.
## Fluids Evaluator
The hydraulic system is examined for necessary characteristics based on the design dimensions and fluid properties.
## Age Evaluator
Looks at the age of a member and applies chance values to see if a member "dies of old age".
## Fitness Evaluator
Applies a proportional threshold to the population's fitness that invalidates members that fall below the minimum fitness threshold.

# Step Three: Mark as Evaluated
The member then has its `isEvaluated` flag set to True so that computational time is saved on the next generation.
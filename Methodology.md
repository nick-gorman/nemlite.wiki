# Introduction
Many descriptions of the internal operation of the NEM reference concepts of the bid stack or merit order. This explanation of dispatch expresses clearly the intent of the NEM to preferentially dispatch low cost generation and high value load. Further to this description the caveat, that the dispatch process takes place subject to relevant constraints is often added. In the more detail descriptions the co-optimisation energy and FCAS markets is also discussed. These standard descriptions of the NEM are mentioned here to highlight the divergence of the description made below, not just in the level of detail, but in the focus. The implementation of the merit order will be outlined, but a large portion of the detail needed to describe the NEM in fact pertains to the mechanisms that constrain its operation and couple the provision of services across both markets and regions.

# Overview
The simplest high level view of the internal operation of Nemlite (and by design the NEM) consists of three concepts, the set of system variables, the objective function and the constraint matrix, together these form a linear program. The system variables represent optimisable quantities for any given dispatch. The objective function describes the total operating cost of the market, it is linear and its assigns each system variable a cost coefficient. The constraint matrix consists of rows that are linear inequalities, these can describe simple bounds on single system variables or create relationships between large sets of systems variable. Describing the market in this way allows for the application of a linear solver to minimise the cost of the system subject to an arbitrary number of linear constraints.

The concept of the bid stack can be mapped directly to the underlying implementation, the system variables represent how much of each component of the bid stack is dispatched, the cost coefficient of each variable represents the price of each bid and the constraint matrix places bounds on each variable equal to their bid quantity.

While frame work of a linear program easily implements the concept of a bid stack, it also contains the potential to represent the variety of other properties the NEM needs to function, including distribution loss factors, regional nodes, interconnectors with variable losses, ramp rates, flexible constraints and multiple coupled service markets.   

|System Variables|x<sub>1</sub>|x<sub>2</sub>|x<sub>2</sub>|...|x<sub>n</sub>| | |
|--|---|--|--|--|--|--|--|
|    |    |    |    |    |   |   |
|Objective Function |c<sub>1</sub>x<sub>1</sub>|c<sub>2</sub>x<sub>2</sub>|c<sub>2</sub>x<sub>2</sub>|...|c<sub>n</sub>x<sub>n</sub>| = | C |
|    |    |    |    |    |   |   |
|Constraint matrix |a<sub>11</sub>x<sub>1</sub>|a<sub>12</sub>x<sub>12</sub>|a<sub>12</sub>x<sub>2</sub>|...|a<sub>1n</sub>x<sub>n</sub>| => | b<sub>1</sub>|
|    |    |    |   | . |   |   |
| |a<sub>m1</sub>x<sub>1</sub>|a<sub>m2</sub>x<sub>2</sub>|a<sub>m2</sub>x<sub>2</sub>|...|a<sub>mn</sub>x<sub>n</sub>| => | b<sub>m</sub>|

# Constructing the Objective Function

# Constructing the Constraint Matrix
In the modelling of the NEM dispatch process the construction of the constraint matrix is the most complicated task. Here the method used in Nemlite is broken down into steps that each describe the process of representing a particular aspect of the NEM inside the constraint martix.

## Dispatch Limits on Bids
### Bid Quantities
### Offer Availability 
### Availability
### Ramp Rates

## Coupling of Unit Dispatch in Energy and FCAS Markets
#### The FCAS Trapezium
#### Joint Capacity Constraints
#### Joint Ramping Constraints

## Representing Regulated Interconnector
### Piecewise representation
### Calculating Segment Bounds
### Calculating Segment Loss Factors
### Attributing Loss Factors to Connected Regions
### Constraining Segment Dispatch Order 

## Representing Market Interconnectors
### Link Bid Quantities 

## Representing Regional Demand
### Representing Generator and Load Contribution to Balancing Supply and Demand
### Representing Interconnector Contribution to Balancing Supply and Demand
### Representing Market Interconnector Contribution to Balancing Supply and Demand

## Representing Generic Constraints
### Connection Point Constraints
### Regional Constraints
### Interconnector Constraints
### Merging Constraints
### Constraint RHS Data
### Constraint Penalty Factors

# Solving the Linear Program

# Calculating The Marginal Cost of Energy

# References
  
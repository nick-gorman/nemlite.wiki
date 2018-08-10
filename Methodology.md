# Introduction
Many descriptions of the internal operation of the NEM reference concepts of the bid stack or merit order. This explanation of dispatch expresses clearly the intent of the NEM to preferentially dispatch low cost generation and high value load. Further to this description the caveat, that the dispatch process takes place subject to relevant constraints is often added. In the more detail descriptions the co-optimisation energy and FCAS markets is also discussed. These standard descriptions of the NEM are mentioned here to highlight the divergence of the description made below, not just in the level of detail, but in the focus. The implementation of the merit order will be outlined, but a large portion of the detail needed to describe the NEM in fact pertains to the mechanisms that constrain its operation and couple the provision of services across both markets and regions.

# Overview
The simplest high level view of the internal operation of Nemlite (and by design the NEM) consists of two concepts, the objective function and the constraint matrix. The objective function describes the total operating cost of the market, it is linear and its assigns each system variable a cost coefficient. The constraint matrix consists of rows that are each a self contained linear inequality, these inequalities can describe simple bounds on single system variables, or create relationships between large sets of systems variable. Describing the market in this way allows for the application of a linear solver to minimise the cost of the system subject to an arbitrary number of linear constraints.

|System Variables| x_{1}|
|----------------|---|
|    |    |    |    |    |

# References
  
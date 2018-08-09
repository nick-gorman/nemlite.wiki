# Introduction
The goal of the Nemlite tool is to provide an open source option for modelling the dispatch process of the Australian National Electricity Market. Specifically it attempts to replicate the performance of the National Electricity Market Dispatch Engine (NEMDE). In order to accomplish this data on generator and load bids, interconnector capacities and losses, regional demand, FCAS requirements and network constraints are all considered. Other complexities such as fast start plant dispatch inflexibility profiles, re-runs for basslink instability region, non-physical losses and compliance status of plants are not considered.

# Current Performance
The performance of Nemlite is measured by preparing inputs for a 5 min dispatch based on Market Management System (MMS) data available from AEMO. Nemlite then uses these inputs to calculate energy prices for each region of the NEM, these prices are compared to the actual prices for this interval and so the error of Nemlite can be measured for a particular interval. Taking a set of intervals a distribution of errors can then be obtained, the figure below displays the error distribution for September 2017.

![Nemlite Backcast](https://github.com/nick-gorman/wiki_images/blob/master/NemliteError.JPG)

# Nemlite and Error
Any model used to represent the central dispatch process will probably contain some degree of error. Fortunately the open nature of data in the NEM allows this error to be quantified, as shown above. This naturally leads to the question of what meaning can be derived from the error distribution. Could this allow the use of p-values and other statistical tools when assessing the meaning of modelling results? This is an area of active investigation and we hope to post updated information soon. 
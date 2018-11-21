# Interface
The goal of the Nemlite tool is to provide an open source option for modelling the dispatch procedure of the Australian National Electricity Market. Its primary interface is a python function that accepts a set of pandas dataframes that define the market to be dispatched and returns a set of pandas dataframes that detail the unit dispatch outcomes, interconnector flows and energy price. It also includes a supporting function that accepts two timestamps and returns a python generator object that yield the set of pandas data frames needed to run Nemlite for the intervals between the two timestamps.

## nemlite.run
```python
energy_prices, unit_dispatch, interconnector_flow = \ 
    nemlite.run(dispatch_unit_information, dispatch_unit_capacity_bids, initial_conditions, 
                regulated_interconnectors, regional_demand, dispatch_unit_price_bids,
                regulated_interconnectors_loss_model, connection_point_constraints, 
                interconnector_constraints, constraint_data, region_constraints, 
                regulated_interconnector_loss_factor_model, market_interconnectors, 
                market_interconnector_price_bids, market_interconnector_capacity_bids, 
                market_cap_and_floor)
```
### Inputs
#### dispatch_unit_information
All dispatch units in the market must be present in this table.

|DUID|DISPATCHTYPE|CONNECTIONPOINTID|REGIONID|TRANSMISSIONLOSSFACTOR|DISTRIBUTIONLOSSFACTOR|
|----|----|----| ----|----|----|
|AGLHAL|GENERATOR|SHPS1| SA1|0.972|1.0|
|APD01|LOAD|VAPD1|VIC1|1.012|1.0|

#### dispatch_unit_capacity_bids
All dispatch units to be dispatched in the market must be present in this table, but do not need to use all bidtypes.

Notes: 
* MAXAVAIL limits cumulative unit dispatch for each bidtype.
* ENABLEMENTMIN, ENABLEMENTMAX, LOWBREAKPOINT and HIGHBREAKPOINT define the FCAS trapezium for non-ENERGY bidtypes, but should be set to zero for ENERGY.

|DUID|BIDTYPE|MAXAVAIL|ENABLEMENTMIN|ENABLEMENTMAX|LOWBREAKPOINT|HIGHBREAKPOINT|BANDAVAIL1|BANDAVAIL2|BANDAVAIL3|BANDAVAIL4|BANDAVAIL5|BANDAVAIL6|BANDAVAIL7|BANDAVAIL8|BANDAVAIL9|BANDAVAIL10|
|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|
|AGLHAL|ENERGY|172|0.0|0.0|0.0|0.0|0|0|0|0|100|0|0|35|0|85|
|APD01|LOWER5MIN|16|50.0|165.0|100.0|165.0|10|6|0|0|0|0|0|0|0|0|

#### initial_conditions, 
#### regulated_interconnectors, 
#### regional_demand, 
#### dispatch_unit_price_bids, 
#### regulated_interconnectors_loss_model, 
#### connection_point_constraints, 
#### interconnector_constraints, 
#### constraint_data, 
#### region_constraints, 
#### regulated_interconnector_loss_factor_model, 
#### market_interconnectors, 
#### market_interconnector_price_bids, 
#### market_interconnector_capacity_bids, 
#### market_cap_and_floor

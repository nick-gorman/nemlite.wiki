# Nemlite function
The dispatch engine is callable as a function:

     price_by_state = nemlite.engine.run(input_generator, cbc_path, save_to=None, 
                                         regions_to_price=None, feed_back=False)

Where: 
* ***input_generator*** is a generator that yields pandas dataframes containing the information required to run dispatch
* ***cbc_path*** is the bath to the the linear solver as an executable file
* ***save_to*** is the path to the folder where detailed dispatch results are saved, if no path is given then no detailed results are saved.
* ***regions_to_price*** is the list of regions that price results are needed for, price fewer regions can speed up runtime significantly on machines where the total number of regions exceeds the number of cores. If no regions are provided then dispatch is run and detailed results can still saved but no prices will be calculated. 
* ***feed_back*** indicates whether the results from one interval of dispatch should be used as the initial condition for the next interval of dispatch. If False then initial conditions (i.e generator initial outputs) must be provided for each dispatch interval. 

# General requirements of the input generator
Why provide inputs through a generator? When dispatch is calculated both with a rich set of inputs (i.e many generators, region, interconnectors and constraints) and for a large set of intervals computational and memory requirements must be carefully balanced. Using a generator allows for computational load to be lowered by preparing the inputs in large batches, many intervals at a time, before the generator loop and then during the loop only those inputs needed for a particular interval can be loaded into memory and yielded.

This list of inputs that the generator is required to yield is provided below. The long term aim is to allow users to omit certain data frames and for this to result in an implicit simplification of the dispatch process, however this functionality is still under development. 
* Generator information (Pandas Data-frame) 
* Capacity bids (Pandas Data-frame) 
* Initial conditions (Pandas Data-frame) 
* Interconnector directions (Pandas Data-frame) 
* Regional demand (Pandas Data-frame) 
* Price bids (Pandas Data-frame) 
* Interconnector piecewise definition (Pandas Data-frame) 
* Connection point constraints (Pandas Data-frame) 
* Interconnector constraints (Pandas Data-frame) 
* Generic constraint data (Pandas Data-frame) 
* Regional constraints (Pandas Data-frame) 
* Timestamp (String)
* Interconnector losses demand coefficients (Pandas Data-frame) 
* MNSP Interconnector definitions (Pandas Data-frame)  
* MNSP price bids (Pandas Data-frame) 
* MNSP capacity bids (Pandas Data-frame) 

# Detailed Breakdown of input tables
Under construction . . . 
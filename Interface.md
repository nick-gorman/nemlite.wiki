# Nemlite function
The dispatch engine is callable as a function:

    `import nemlite` 

    `price_by_state = nemlite.engine.run(input_generator, cbc_path, save_to=None,` 
                                        `regions_to_price=None, feed_back=False)`

Where: 
* input_generator is a generator that yields pandas dataframes containing the information required to run dispatch
* cbc_path is the bath to the the linear solver as an executable file
* save_to is the path to the folder where detailed dispatch results are saved, if no path is given then no detailed results are saved.
* regions_to_price is the list of regions that price results are needed for, price fewer regions can speed up runtime significantly on machines where the total number of regions exceeds the number of cores. If no regions are provided then dispatch is run and detailed results can still saved but no prices will be calculated. 
* feed_back indicates whether the results from one interval of dispatch should be used as the initial condition for the next interval of dispatch. If False then initial conditions (i.e generator initial outputs) must be provided for each dispatch interval. 

# General requirements of the input iterator

# Detailed Breakdown of input tables
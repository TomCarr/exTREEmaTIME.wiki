## Function for performing core divergence time analyses

exTREEmaTIMEmain(tree,\
auto_rates,\
auto_rates_type,\
max_rate_unit,\
min_rate_unit,\
rmax,\
rmin,\
noise_level,\
root_max,\
root_min,\
n_max_constraints,\
max_constraints_clade,\
max_constraints_ages,\
n_min_constraints,\
min_constraints_clade,\
min_constraints_ages,\
calibration_implementation_precision **_(removed in version 1)_**,\
tip,\
sample_time,\
output_directory)

**Note: see example folder for further clarification on how to specify inputs**

### arguments:

**tree:** input phylogenies with molecular branch lengths. A list of phylo objects. Can be a single tree, or many trees (eg. bootstrap replicates)

**auto_rates:** 1 or 0. 1 will use [SetAutoRates](https://github.com/TomCarr/exTREEmaTIME/wiki/Defining-minimum-and-maximum-substitution-rates-with-SetAutoRates) to define rmax and rmin, 0 will not.

**auto_rates_type:** 1 or 2. Specifies the version of [SetAutoRates](https://github.com/TomCarr/exTREEmaTIME/wiki/Defining-minimum-and-maximum-substitution-rates-with-SetAutoRates) that will be used.

**max_rate_unit:** numeric vector with which to scale calculations of rmax in [SetAutoRates](https://github.com/TomCarr/exTREEmaTIME/wiki/Defining-minimum-and-maximum-substitution-rates-with-SetAutoRates).

**min_rate_unit:** numeric vector with which to scale calculations of rmin in [SetAutoRates](https://github.com/TomCarr/exTREEmaTIME/wiki/Defining-minimum-and-maximum-substitution-rates-with-SetAutoRates).   

**rmax:** specified value for the maximum substitution rate. This value will be used if auto_rates is set to 0. Set this parameter to 0 if auto_rates is set to 1. 

**rmin:** specified value for the minimum substitution rate. This value will be used if auto_rates is set to 0. Set this parameter to 0 if auto_rates is set to 1.

**noise_level:** branch length in input tree below which violations of rmax and rmin are tolerated. Required to account for stochasticity in substitution process, and to prevent very short branches having an excessive impact on the analysis

**n_max_constraints:** the number of maximum age constraints specified as a numeric vector. Several calibration strategies can be inputted into an analysis, with each value in this vector specifying the number of maximum constraints in each strategy. 

**max_constraints_clade:** nested lists for each calibration strategy containing the tips that define each node with a maximum constraint

**max_constraints_age:** nested lists for each calibration strategy containing the age of each maximum constraint 

**n_min_constraints:** equivalent to _n_max_constraints_, but refers to minimum constraints   

**min_constraints_clade:** equivalent to _max_constraints_clade_, but refers to minimum constraints

**min_constraints_age:** equivalent to _max_constraints_age_, but refers to minimum constraints 

**calibration_implementation_precision **_(removed in version 1)_**:** numeric value defining the percision with which temporal calibrations are implemented. Smaller values are more precise but slower

**tip:** a vector of tip labels in the input tree. 

**sample_time:** a list, with each list containing the minimum and maximum sampling time for each tip label

**output_directory:** directory in which to write output files

### outputs:

min_ages_tree, max_ages_tree, a summary of table of substitution rates for each branch









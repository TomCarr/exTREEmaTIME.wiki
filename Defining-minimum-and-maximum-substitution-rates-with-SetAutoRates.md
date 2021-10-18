SetAutoRates has two different versions. Both of these should be used cautiously and they only act as a guide to defining minimum and maximum substitution rates to incorporate into the analysis. Broadly, version “1” defines rates based on the differences in the root-to-tip distance in the input tree. Version “2” defines rates based on differences between the lengths of sister pairs of terminal branches. Below we summarise how each version works in more detail. 

### Version 1

A value for the minimum substitution rate is calculated by dividing the minimum root to tip length in the input tree (which is in units of n) by the midpoint between the minimum and maximum constraint at the root node. A value for the maximum substitution rate is calculated by dividing the maximum root to tip length in the input tree (which is in units of n) by the midpoint between the minimum and maximum constraint at the root node. If the analysis can reach completion with these two values, these values are retained. Otherwise, the minimum value is divided by the subsequent value for “unit”, and the maximum value multiplied by the subsequent value for “unit” such that there is a larger range between the substitution rates. 

### Version 2

The method takes all sister pairs of terminal branches from the input phylogeny. The branches in each pair have a known sampling time and both originated at the same time in the past. Therefore, the magnitude of variation in substitution rates between the sister branches can be calculated. The method selects the sister pair of branches with the largest difference in substitution rates, with this pair being used as a basis for estimating rmax (the maximum possible substitution rate) and rmin (the minimum possible substitution rate). rmax is then calculated with equation 1:\
\
_r_<sub>_maxdiff_</sub> = _maxdiff_∗_unit_∗(_μ_(_n_<sub>_roottip_</sub>)/_rootage_<sub>_min_</sub>)\
\
where maxdiff is the largest proportional increase in r among the sister pairs of terminal branches in the input phylogeny, unit is the value that increases linearly from 1 until the full exTREEmaTIME analysis can reach completion, _μ_(_n_<sub>_roottip_</sub>) is the mean root to tip branch length (in units of _n_) across the entire input phylogeny, and _rootage_<sub>_min_</sub> is the minimum possible root age. Note that _μ_(_n_<sub>_roottip_</sub>)/_rootage_<sub>_min_</sub> is equivalent to _n/t_, with the value for _t_(_rootage_<sub>_min_</sub>) being the smallest possible value. max and unit then scale 𝜇(𝑛<sub>𝑟𝑜ot𝑡𝑖𝑝</sub>)/𝑟𝑜𝑜𝑡𝑎𝑔𝑒<sub>𝑚𝑖𝑛</sub> according to the degree of variation in _r_ observed in the input phylogeny (_max_) and the degree of variation in _r_ required for the analysis to reach completion (_unit_). _r_<sub>_min_</sub> is then calculated with equation 2\
\
_r_<sub>_min_</sub> = (_μ_(_n_<sub>_roottip_</sub>)/_rootage_<sub>_max_</sub>)/_maxdiff_ ∗ _unit_
\
where _rootage_<sub>_max_</sub> is the oldest possible root age.

SetAutoRates has two different versions. Both of these should be used cautiously and they only act as a guide to defining minimum and maximum substitution rates to incorporate into the analysis. Broadly, version “1” defines rates based on the differences in the root-to-tip distance in the input tree. Version “2” defines rates based on differences between the lengths of sister pairs of terminal branches. Below we summarise how each version works in more detail. 

### Version 1

A value for the minimum substitution rate is calculated by dividing the minimum root to tip length in the input tree (which is in units of n) by the midpoint between the minimum and maximum constraint at the root node. A value for the maximum substitution rate is calculated by dividing the maximum root to tip length in the input tree (which is in units of n) by the midpoint between the minimum and maximum constraint at the root node. If the analysis can reach completion with these two values, these values are retained. Otherwise, the minimum value is divided by the subsequent value for “unit”, and the maximum value multiplied by the subsequent value for “unit” such that there is a larger range between the substitution rates. 

### Version 2

The method takes all sister pairs of terminal branches from the input phylogeny. The branches in each pair have a known sampling time and both originated at the same time in the past. Therefore, the magnitude of variation in substitution rates between the sister branches can be calculated. The method selects the sister pair of branches with the largest difference in substitution rates, with this pair being used as a basis for estimating _r<sub>max</sub>_ (the maximum possible substitution rate) and _r<sub>min</sub>_ (the minimum possible substitution rate). _r<sub>max</sub>_ is then calculated with equation 1:\
\
_r<sub>maxdiff</sub> = maxdiff∗unit∗(μ(n<sub>roottip</sub>)/rootage<sub>min</sub>)_\
\
where maxdiff is the largest proportional increase in _r_ among the sister pairs of terminal branches in the input phylogeny, unit is the value that increases linearly from 1 until the full exTREEmaTIME analysis can reach completion, _μ(n<sub>roottip</sub>)_ is the mean root to tip branch length (in units of _n_) across the entire input phylogeny, and _rootage<sub>min</sub>_ is the minimum possible root age. Note that _μ(n<sub>roottip</sub>)/rootage<sub>min</sub>_ is equivalent to _n/t_, with the value for _t(rootage<sub>min</sub>)_ being the smallest possible value. _max_ and _unit_ then scale _μ(n<sub>roottip</sub>)/rootage<sub>min</sub>_ according to the degree of variation in _r_ observed in the input phylogeny (_max_) and the degree of variation in _r_ required for the analysis to reach completion (_unit_). _r<sub>min</sub>_ is then calculated with equation 2\
\
_r<sub>min</sub> = (μ(n<sub>roottip</sub>)/rootage<sub>max</sub>)/maxdiff ∗ unit_\
\
where _rootage<sub>max</sub>_ is the oldest possible root age.

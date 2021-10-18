SetAutoRates has two different versions. Both of these should be used cautiously and they only act as a guide to defining minimum and maximum substitution rates to incorporate into the analysis. Broadly, version “1” defines rates based on the differences in the root-to-tip distance in the input tree. Version “2” defines rates based on differences between the lengths of sister pairs of terminal branches. Below we summarise how each version works in more detail. 

### Version 1

A value for the minimum substitution rate is calculated by dividing the minimum root to tip length in the input tree (which is in units of n) by the midpoint between the minimum and maximum constraint at the root node. A value for the maximum substitution rate is calculated by dividing the maximum root to tip length in the input tree (which is in units of n) by the midpoint between the minimum and maximum constraint at the root node. If the analysis can reach completion with these two values, these values are retained. Otherwise, the minimum value is divided by the subsequent value for “unit”, and the maximum value multiplied by the subsequent value for “unit” such that there is a larger range between the substitution rates. 

### Version 2

The method takes all sister pairs of terminal branches from the input phylogeny. The branches in each pair have a known sampling time and both originated at the same time in the past. Therefore, the magnitude of variation in substitution rates between the sister branches can be calculated. The method selects the sister pair of branches with the largest difference in substitution rates, with this pair being used as a basis for estimating rmax (the maximum possible substitution rate) and rmin (the minimum possible substitution rate). rmax is then calculated with equation 1:\
𝑟<sub>𝑚𝑎𝑥diff</sub> = 𝑚𝑎𝑥∗𝑢𝑛𝑖𝑡∗(𝜇(𝑛<sub>𝑟𝑜𝑜𝑡𝑡𝑖𝑝</sub>)/𝑟𝑜𝑜𝑡𝑎𝑔𝑒<sub>𝑚𝑖𝑛</sub>)\
where maxdiff is the largest proportional increase in r among the sister pairs of terminal branches in the input phylogeny, unit is the value that increases linearly from 1 until the full exTREEmaTIME analysis can reach completion, 𝜇(𝑛<sub>𝑟𝑜𝑜𝑡𝑡𝑖𝑝</sub>) is the mean root to tip branch length (in units of n) across the entire input phylogeny, and 𝑟𝑜𝑜𝑡𝑎𝑔𝑒<sub>m𝑖𝑛</sub> is the minimum possible root age. Note that 𝜇(𝑛<sub>𝑟𝑜𝑜𝑡𝑡𝑖𝑝</sub>)/𝑟𝑜𝑜𝑡𝑎𝑔𝑒<sub>𝑚𝑖𝑛</sub> is equivalent to n/t, with the value for _t_(𝑟𝑜𝑜𝑡𝑎𝑔𝑒<sub>𝑚𝑖𝑛</sub>) being the smallest possible value. max and unit then scale 𝜇(𝑛<sub>𝑟𝑜ot𝑡𝑖𝑝</sub>)/𝑟𝑜𝑜𝑡𝑎𝑔𝑒<sub>𝑚𝑖𝑛</sub> according to the degree of variation in _r_ observed in the input phylogeny (max) and the degree of variation in r required for the analysis to reach completion (unit). r<sub>min</sub> is then calculated with equation 2

(2) r<sub>min</sub> = (𝜇(𝑛<sub>𝑟𝑜𝑜𝑡𝑡𝑖𝑝</sub>)/𝑟𝑜𝑜𝑡𝑎𝑔𝑒<sub>𝑚𝑎𝑥</sub>)/𝑚𝑎𝑥 ∗ 𝑢𝑛𝑖t

where rootage<sub>max</sub> is the oldest possible root age.

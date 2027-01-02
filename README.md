# Adapting to Multiple Optimal Arms without Logarithmic Loss

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/multiple-optimal-arms-rank-offset.html) | [DOI](https://doi.org/10.5281/zenodo.25826942) | [alphaXiv](https://www.alphaxiv.org/abs/2701.multiple-optimal-arms-bandit-adaptation)

A bandit learner can exploit a large fraction of optimal arms. How much does it cost to be wrong about this fraction? We give a finite-horizon tradeoff with matching upper and lower bounds up to constants. Under a unit absolute moment bound of known order 1 < r ≤ 2, one policy with budget T^(1/r) ≤ B ≤ T achieves expected regret at most C_r(1-p)min{T,B+T/(pB)^(r-1)} for every unknown optimal fraction p. It does not know the optimal mean. For bounded rewards the tradeoff removes logarithmic overhead from exponent-level adaptation guarantees. The policy randomly orders arms and penalizes later positions more heavily. For any fixed positive gap, its total exploration charge summed over all positions is O_r(B). Averaging this inequality over the random order avoids a harmonic sum of worst-case charges. A capped exploration argument gives the converse even when the two optimal sets must overlap.

Research question: What is the price of adapting to an unknown number of optimal arms? A random ordering of the arms and a penalty for later positions give a sharp finite-horizon tradeoff.

Keywords: stochastic bandits, multiple optimal arms, adaptive regret, heavy tails, Pareto frontier

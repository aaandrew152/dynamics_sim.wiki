Currently three dynamics processes are available:
WrightFisher, Moran, and Replicator dynamics

Optional keywords are utilized as follows:
dynamics_kwargs=dict(pop_size=50):
* pop_size=100, size of the population  
* stochastic=False, whether the game should be stochastic or deterministic  
* uniDist=False, whether the initial population distribution of the stochastic game should be drawn from a uniform distribution normally it is drawn from a monomial which places a higher probability upon non-skewed population proportions.
* selection_strength=1, the degree to which the payoffs determine following generations
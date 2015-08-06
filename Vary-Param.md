vary_param is a method of the VariedGame class.

It varies one variable and runs multiple iterations recording the proportions of equilibria found over the iterations.

Required parameters:
* kw, the keyword of the game to vary
* low_high_num_steps, a tuple ex (1, 3, 10) first the starting value of the keyword,  next the ending value of the keyword, and lastly the number of steps to vary.

Optional parameters:
* **kwargs, options to change the simulations run, see [[Simulate Many|Simulate Many]] for examples.
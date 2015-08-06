The simulate method is a class method of the GameDynamicsWrapper class which is used to run a basic simulation.

It has no required parameters and if simply used it will run the default number of generations in a simulation.

The optional parameters are:
* num_gens, the number of generations for the simulation. Default - DEFAULT_GENERATIONS
* graph, the [[graph|graph]] options to be included, see link for more details. Default - dict('on'=1)
* return_labeled, whether or not the graph should be labeled. Default - True

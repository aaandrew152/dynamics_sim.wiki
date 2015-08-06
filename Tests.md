Lets break down a test and list the possibilities,

    def test_single_simulation(self):#Runs the program and outputs time plot
        s = GameDynamicsWrapper(Costly_Signaling, WrightFisher, game_kwargs=dict(a=2)
        s.simulate(num_gens=50)

First choose a name for the test (test_single_simulation)
This name can be any valid python string and will have no effect on the simulation  

* Generate the game wrapper s = GameDynamicsWrapper(...), note: VariedGame is an option if you would like to run multiple simulations varying parameters accross them
* First argument is the game to run (Costly_Signaling)  
* Second argument is dynamics processes (WrightFisher)  
* 'game_kwargs' is an optional dictionary argument which changes parameters of the game (otherwise their default values chosen in game_LINK will be used)  
* 'dynamics_kwargs_LINK' is an optional dictionary argument which changes dynamics parameters (see link for options)

Finally choose which simulation(s) the test should run (multiple instances of this line will run multiple simulations).

    s.simulate(...)

If using GameDynamicsWrapper either [[simulate|Simulate]] or [[simulate_many|Simulate Many]] can be used 

If using VariedGame vary_param_LINK varies one parameter and vary_2params_LINK varies two parameters


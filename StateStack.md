# StateStack

The core of the JRPG, the StateStack keeps track of all possible states that the system can be. Due to its stack nature, it makes it easy to quickly change between states while keeping everything in the previous stack still there. 

Switching states is as easy as `gameStack.Push("gamestate");`, which will switch control of the stack to the State that is stored by "gamestate". 

You can easily add on new IStates, just implement logic for updating and rendering, and the rest is taken care of.


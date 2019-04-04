[Previous Page - Section 2 Develop My Algorithm (2/7)](Online-System-Develop-My-Algorithm-P2)
***
## Section 2 - DEVELOP MY ALGORITHM
### 1. How to prepare my algorithm

In your player image two directories exists: ‘examples’ and ‘my_strategy’. Please note that if your strategy is deep learning, you have a GPU instance with the same structure of your development instance that you should use to train your strategy code. 

<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-System-Manual/blob/master/images/developmentinstance.png" width="600"></img></p>

The ‘examples’ directory contains the examples codes provided by the WCG AI Masters developers that can be used as the starting point in your development process. Examples in Python and C++ are provided (except for the deep learning example that is provided only in Python). The examples consists on:

* _general_check-variables_: example code to check all the information received from the simulator since the beginning of the game.
* _general_frame-skip_: example code on how to skip frames (useful for deep learning strategies).
* _general_image-fetch_: example code on how to use the field images received from the simulator (useful for strategies that use computer vision techniques).
* _player_skeleton_: example code with just the basic blocks necessary to build your implementation.
* _player_random-walk_: example code that move the robots randomly.
* _player_rulebased-A_: example code that creates a set of strategic rules to control the robots. 
* _player_rulebased-B_: example code that creates a set of strategic rules to control the robots.
* _player_deep-learning-train_: example code that train one robot to follow the ball using Deep Q-learning.
* _player_deep-learning-play_: example code that play the neural network trained in the ‘player_deep-learning-train’ code. A similar structure should be used as your executable when submitting your deep learning implementation.

The ‘my_strategy’ directory will be used for your strategy submission and can also be used during your development process (you can create other directories in your instance for additional versions of your strategy code).


***
[Next Page - Section 2 Develop My Algorithm (4/7)](Online-System-Develop-My-Algorithm-P4)
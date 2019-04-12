[Previous Page - Section 2 Develop My Algorithm (6/7)](Online-System-Develop-My-Algorithm-P6)
***
## Section 2 - DEVELOP MY ALGORITHM - ONLINE SIMULATOR

After you start your simulation you will be redirected to a new page where it is possible to control the simulation parameters and see the online instances of the WCG AI Masters Robot Soccer simulator.

Please note that after you turn on your simulation, it takes around 10 minutes to boot up and prepare the web Simulator instance. If you experience an error while connecting just wait for couple minutes and try to reconnect.

### 1. Simulation Parameters

It is possible to control the following simulation parameters:

* Game Time: control the time of each half. The default value is 300 seconds for each half.
* Deadlock: if True, deadlock fouls are active. The deadlock foul is described in the simulator manual.
* Repeat: if True, the game is repeated infinitely (useful for deep learning strategies). When repeat is active, at the end of each game you receive the flag EPISODE_END and the game is restarted. When repeat is not active, at the end of the game you receive the flag GAME_END. More details are presented in the simulator manual.
* Team A Executable: path to your red team executable file.
* Team B Executable: path to your blue team executable.

If your chosen strategy is rule-based, your executables should be located in your CPU instance. If your chosen strategy is deep learning, your executables should be located in your GPU instance.

<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-System-Manual/blob/master/images/simulator-page.png" width="600"></img></p>

### 2. Control my simulation

In your simulator instance it is possible to control the following aspects of the simulator:

* Play: start the simulation.
* Pause: pause the simulation.
* Reset: reset the simulation. Use this button after making changes in your code or changing simulation parameters.

If you are training a deep learning solution, do not use the simulator instance “Power” button to quit the page, as it is going to pause your current simulation. Just close the brower page and the simulator will keep the simulation running until the next time you connect to the simulator instance.

<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-System-Manual/blob/master/images/simulatorinstance.png" width="600"></img></p>

### 3. Get feedback

While developing your algorithm constantly will be necessary to get a feedback of your training process and of the variables received. This can be achieved using the console provided in your online simulation instance. Default configuration messages of the simulator and messages printed by your strategy code are showed in the console.

<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-System-Manual/blob/master/images/consoleinformation.png" width="600"></img></p>

***
[Next Page - Section 3 Submit An Implementation (1/2)](Online-System-Submit-An-Implementation-P1)
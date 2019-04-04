[Previous Page - Section 3 Submit An Implementation (2/2)](Online-System-Submit-An-Implementation-P2)
***
## Section 4 - FREQUENTLY ASKED QUESTIONS (FAQ)

### 1. My program is on the right folder, but the simulator throws “executable does not exist or cannot run” message. What should I do?

Probably your program is not an executable file. Check Section 2 of the Online System manual to get more details on how to run your Python and C++ codes.

### 2. I copied my program from my windows computer to my development instance but I am getting errors related to the end of the line in my code. What should I do?

Text Files created on DOS/Windows have different line endings than files created on Unix/Linux. You can use the package _dos2linux_ provided in your development instance to convert your program.

### 3. In which order should I start to check the examples?After you create and finish your python code, you can make it executable by the WCG AI Masters simulator using the following command: 

It is advisable that you start with the _skeleton_ and _random_walk_ examples as they are really simple and will teach you the building blocks of the robot soccer program and how to fetch the basic information from the simulator to start your code. After you are familiar with them you can jump into the _rule-based_ and _deep learning_ examples.

### 4. I changed my CMakeLists.txt while developing my code but I keep getting the error saying that I am not able to find the “../common/ai_base.cpp”. What should I do?

If you are developing your C++ code in a folder different than the examples folder you should change the path of the external communication libraries in the _add_executable() _and _include_directories()_ part. It will be changed from “../common/ai_base.cpp” to “/home/wcg/examples/common/ai_base.cpp” for example.

### 5. I don’t understand what the autobahn and twisted libraries does in the example codes. Can I delete them?

These two libraries are responsible for the communication between your program and the simulator. You cannot delete them. Check the comments on the examples for more details

### 6. After I press play in the simulator nothing happens, am I doing something wrong?

If your strategy code has an error, the simulator will wait around 30 seconds until close the connection and return. Log and error messages will be printed in the console that can help you to debug your code.

### 7. I am experiencing connection problems with the online Simulator. What can I do?

Our servers are located in Seoul, South Korea. Therefore, depending on your location, connection problems can happen. Your simulation, on the other hand, is not affected by the connection problems.

### 8. Why do I receive an error message when I connect to my simulator instance?

After you click “Start Simulation”, the simulator instance takes about 5 minutes to turn on and load the drivers necessary for the streaming of the simulation for your browser. After that time, the simulator boot is complete and it should work normally. If not, contact us via e-mail describing the error you are experiencing.

***
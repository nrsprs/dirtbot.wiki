# **Welcome to the DirtBot wiki!**

### DirtBot is an automatic seed plug tray filling system that automates the seed planting process. 

**DirtBot** is written for a MEGA ADK 2650 board using the atmelavr AVR system for the 565 Engineering Capstone Engineering Class of 2024 at RIT. 

Software Breakdown: 
The system is compiled using PlatformIO and clang gcc. The main routine is saved to src/main.cpp and will be compiled and flashed to the MEGA when the project is built and uploaded. 

External imported libraries are: 

`LiquidCrystal, MotorDriver, Wire, Stepper, AccelStepper, elapsedMillis, EnableInterrupt, QuadratureEncoder, InputDebounce, Dictionary, Encoder, Vector, EncoderSteps`

To download the source code, run:

`git clone https://github.com/nrsprs/dirtbot.git` 

Install the Platform IO extension in the Visual Studio Code and open the project directory. This should automatically open and load the `platform.ini` file to initialize the environment. If the environment does not initialize, open and save the `platform.ini` file. 

To build and run the source code:
* Run the editor command `Platform IO: Build`
* Upload the built code: `Platform IO: Upload`
### BrainMetabolismModeling
This repository is an experimental approach to study energy metabolism inside the brain. The main cells studied are astrocytes and neurones. Full details in the [paper](https://www.pnas.org/doi/10.1073/pnas.2305035121#data-availability) associated.

## Installation
# Clone the repository
Clone this repository in your favorite directory. 

# Get RAVEN 
- Clone [RAVEN](https://github.com/SysBioChalmers/RAVEN)
- Add the path of raven to your matlab. For that open matlab and in your console write : `addpath('/my/path/to/raven')`
- Initialize RAVEN with `initRaven`
- don't hesitate to ask gpt the goat

# Get CPLEX
- Install CPLEX V12.10 for your OS.
- Add the path to your matlab with `addpath(genpath('/path/to/CPLEX'))`

# Get matTFA
- Clone the repository with git clone https://github.com/EPFL-LCSB/matTFA.git.
- *If you have a version of cobra disinstall it as it is contained in matTFA* (with `rmpath(genpath("/Users/gregoirepachebat/cobratoolbox"))`)
- Add the path to your matlab

# get the right solver
- Write `changecobrasolver('cplex_direct')`
- then `setRavenSolver('cobra')`

That is it for the software installation.

## Files to run
The main file to run to get the data from the [paper](https://www.pnas.org/doi/10.1073/pnas.2305035121#data-availability) is runFullModelSim. Important to note youhave to change the initial directory at the top (line 3)



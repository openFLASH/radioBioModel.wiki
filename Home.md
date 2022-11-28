This repository contains the [Matlab](https://nl.mathworks.com/products/matlab.html) implementation of the radiochemical model described in the article ""
[A physicochemical model of reaction kinetics supports peroxyl radical recombination as the main determinant of the FLASH effect](https://doi.org/10.1016/j.radonc.2020.06.001) ".

To reference  this library in your publications, quote: 'The https://github.com/openFLASH/radioBioModel library implements the radio-biological model of Labarbe et al.  Radiotherapy & Oncology (2020) Volume 153, P303-310'.

# User manual

The '/scripts' directory  contains the scripts to use to start a simulation.

The '/function' directory  contains the functions carrying out the computation.

## Simulation with continuous beam

To start a simulation with a continuous beam, use the script `scripts\radiochemical\oxygenKinetics.m`

Before starting the script, several simulation parameters can be defined in the script

| **Variable name** | **Variable type**  |**Description** |
| :----------- | :----------- | :----------- |
|doseRate| Vector of double | Define the average dose rate (Gy/s) of the beam. If there are several values in the vector, the simulation is repeated for each value sequentially.|
|TotalDose| Vector of double | Define the total dose (Gy) deposited by the beam. If there are several values in the vector, the simulation is repeated for each value sequentially.|
|O2| Vector of double | Define the initial oxygen concentration (umol/l). If there are several values in the vector, the simulation is repeated for each value sequentially.|
|param.pH |double| pH at which the simulations are run|
|TimeSimuMax|double|Duration (s) of the simulation. The last species concentration is computed at time = TimeSimuMax|
|TimeStep|double| Time interval (s) between simulation points|


After starting the script, the computation will be run for every combination of dose, dose rate and initial oxygen concentration.

The results are displayed in Matlab plots.
In addition, the results are saved on disk in Matlab .mat files. The following variables are saved:
* Area under the cruve
* Oxygen concentration as a function of time
* ROO* radical concentration as a function of time


## Simulation with pulsed beam

To start a simulation with a pulsed beam, use the script `scripts\radiochemical\oxygenKinetics_Period.m`

Before starting the script, several simulation parameters can be defined in the script

| **Variable name** | **Variable type**  |**Description** |
| :----------- | :----------- | :----------- |
|doseRate| double | Define the average dose rate (Gy/s) of the beam. |
|TotalDose| double | Define the total dose (Gy) deposited by the beam. |
|O2| double | Define the initial oxygen concentration (umol/l). |
|param.pH |double| pH at which the simulations are run|
|Period| Vector of double| Period (s) between two successive pulses. If there are several values in the vector, the simulation is repeated for each value sequentially.|
|DutyCycle|Vector of double| Duty cycle (fraction) between the beam ON and the total period of one pulse. DutyCycle = 0.2 means that during one period, the beam is ON for 20% of the time and OFF for 80% of the time.  If there are several values in the vector, the simulation is repeated for each value sequentially.|
|TimeSimuMax|double|Duration (s) of the simulation. The last species concentration is computed at time = TimeSimuMax|
|TimeStep|double| Time interval (s) between simulation points|

After starting the script, the computation will be run for every combination of period and duty cycle.


## Modifying the rate constants

The rate constants of the radio-chemical equations are defined in the files `paramKinectisDiffusion.m` and `paramRadiolytic.m`.
If one wants to change the value of the rate constants, it is of course possible to modify these two files.

However, there is a method to change the value of the rate constants during the execution of the script by calling the function `set_k_in_param.m`.
There is an example of the use of `set_k_in_param.m` in the script `scripts\radiochemical\oxygenKinetics_kSensitivity.m` that can be used to study the sensitivity of the model to the value of the rate constants.

Here is an excerpt from `oxygenKinetics_kSensitivity.m` :

```
param = paramRadiolytic();
kName = { 'kb2'           , 'kbr'    , 'kbr2'           , 'kb3'       , 'kb11'    , 'kb8'    , 'kROOself'     , 'AUCmax'  }
k0    = [  3.2388222481e4 , 3.924299 , 7.202635958249e6 ,  712.793261 , 91.241443 , 0.155211 , 1.2791236753e4 ,  25.457972];
param = set_k_in_param(param,k0,kName);
```

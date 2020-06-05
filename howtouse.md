# How to run IBASAM ?

IBASAM simulation can be run using default parameters (corresponding to [Scorff river](https://www6.inra.fr/diapfc/Dispositifs/Observatoires-in-natura/Scorff)) with the commands below :

1. Load Ibasam library in R:
``` R
library(Ibasam)
```

2. Run a simulation using the [demoIbasam](https://github.com/Ibasam/IBASAM/blob/master/IBASAM/R/demoIbasam.R) function:
``` R
demoIbasam(10)
```
with 10 being the number of years to simulate.

**Arguments**
``` R
demoIbasam(nYears, CC_Temp, CC_Amp, plotting = TRUE, window = FALSE, returning = FALSE, success = TRUE, empty = TRUE)
```
* nYears: number of years to simulate. 
* CC_Temp: increase of average water temperature (in degrees Celsius) over the simulation (ex: CC_Temp = 3). See [section](riverclimate) for more information.
* CC_Amp: increase of amplitude of water flow over the simulation (ex: CC_Amp = 1.25, i.e. +25%). See [section](riverclimate) for more information.

# How to personalize IBASAM ?

Note that, the [demoIbasam](https://github.com/Ibasam/IBASAM/blob/master/IBASAM/R/demoIbasam.R) function can be modified to adjust parameters values to your system.
1. Create a copy of [demoIbasam](https://github.com/Ibasam/IBASAM/blob/master/IBASAM/R/demoIbasam.R). For example, *myIbasam.R*
3. Rename the function and modify parameters values (see [parametrization](Parametrization) section):
``` R
myIbasam <-
function (nYears, CC_Temp, CC_Amp, plotting = TRUE, window = FALSE, returning = FALSE, 
    success = TRUE, empty = TRUE) 
{
  ...
}
```
2. And then, load the new function in R:
``` R
source(myIbasam.R)
myIbasam(10)
```

# Reproduction

See [Code](https://github.com/Ibasam/IBASAM/blob/fdbb06e7920cd1f61e32a2dff36843bb077a4ce6/IBASAM/src/Collection.cpp#L750-L1004).

## Context
Only sexually mature individuals at reproduction time were concerned by this process. They were first grouped in three pools: anadromous females (AF), anadromous males (AM) and mature parr (MP). Mature female parr are only rarely observed in natural populations and were also set to happen very seldom in IBASAM; Parameters were setup according to this hypothesis (see the corresponding SM3 and SM7 parameters in XXXX). 

## Modeling
During the reproduction process, anadromous males (AM) and mature parr (MP) were pooled together with the anadromous females. Each AF_i was attributed randomly a potential number of AM as potential mates according to a Poisson distribution of parameter MeanNMales (Table 2).

$$ Nmales ~ Poisson(MeanNMales) $$

 AF were sorted along their weight (W) and were attributed in order Nmalesi specific AM depending on the availability and the weight of these AM and the potential number of AM just drawn. If for an AF i the number of available AM was lower than the potential number of AM then all the available AM were attributed to i. Otherwise, AMs were successively and randomly picked among the available AM with for each of these AM j a probability to be selected following: 


# Redd creation

New individuals were born at the beginning of each summer step. For each redd, a date of emergence of the alevins from the gravel of their redd (DateEmergencei) was computed depending on the cumu- lated daily water temperatures during winter. A degree day (DD) threshold for emergence, DDEmergei, was chosen from a uniform distribution between DDEmergeMin and DDEmergeMax (Table 2). DateEmergencei was then chosen as the day on which the sum of T(t) (the water temperature for day t, see Section 2.1.7.9) commenc- ing on DateReprodi exceeded DDEmergei . In each redd, egg mortality was influenced by river temperature, river flow and a global pop- ulation density effect. Thus a survival rate component integrating the temperature effect (tSurvivali) until emergence was computed as:
Welcome to the IBASAM wiki!
       
[[https://github.com/Ibasam/IBASAM/blob/master/image/ibasam.png|alt=ibasam]]

# What is MetaIBASAM?

MetaIBASAM is an extension of IBASAM (Individual BAsed SAlmon Model) developed with an individual-based demo-genetic structure and integrating a significant amount of knowledge on [*Salmo salar*](http://www.fishbase.se/summary/Salmo-salar.html), to simulate a set of population.

# What is MetaIBASAM’ goal?

MetaIBASAM is a cohesive and novel tool to assess the effect of potential stressors on evolutionary demography of Atlantic salmon. It includes a demo-genetic structure coupled with the explicit representation of individual variability, complex life histories, and allows dispersal between populations.

# How does MetaIBASAM work?

To enhance realism, IBASAM has been developed in the framework of pattern-oriented modelling with multiple patterns validation at population levels using specific data collected over 15 yrs on the Scorff river, France. The genetic transmission of traits is included to allow evolutionary changes in Atlantic salmon life history.

Please see [model description](ibasam) for full explanations, graphics of some of the mathematical functions used and code.

# How to use MetaIBASAM?

The MetaIBASAM model was developed in C++ and interfaced as a shared library for R (R Development Core, 2010) to make easy the statistical analyses of model outputs. The C++ source codes and R scripts to create and use the model as R package are available online on Github. More detailed explanations are provided here:

[Installation procedure](installation)

[How to Use](howtouse)

# How to contribute to MetaIBASAM? 

[Contribution guidelines for this project](docs/CONTRIBUTING.md)

[Contents of the folder](docs/contents.md)



# References  

Piou, C., Taylor, M. H., Papaïx, J., & Prévost, E. (2015). Modelling the interactive effects of selective fishing and environmental change on Atlantic salmon demogenetics. *Journal of Applied Ecology*, 52(6), 1629-1637. [Link](http://onlinelibrary.wiley.com/doi/10.1111/1365-2664.12512/abstract)

Piou, C., Prévost, E. (2013). Contrasting effects of climate change in continental vs. oceanic environments on population persistence and microevolution of Atlantic salmon. *Global Change Biology*, 19 (3) : 711-723. [Link](http://onlinelibrary.wiley.com/doi/10.1111/gcb.12085/abstract)

Piou, C. & Prévost, E. (2012) A demo-genetic individual-based model for Atlantic salmon populations: Model structure, parameterization and sensitivity. *Ecological Modelling*, 231, 37–52. [Link](http://www.sciencedirect.com/science/article/pii/S0304380012000543)
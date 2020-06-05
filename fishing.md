# IMPACTS OF SELECTIVE FISHING

Changes in life-history traits have been observed in many exploited fish species over past decades. This led to the ‘fisheries-induced evolution’ hypothesis proposing that fisheries may be causing genetic changes to populations through selective harvesting. The submodel [**fishing**](fishing) allows to investigate the relative importance of selective fishing and environmental change scenarios on population.

Fishery mortality on returning individuals was simulated by the removal of a proportion of each sea age class (1SW or MSW, base proportion of 15%) from the population at the end of summer step, that is after the observation of number of returns and proportions of MSW. See [Code](https://github.com/Ibasam/IBASAM/blob/0a80e276155c90c66fe19db7ad2c315796ad6f08/IBASAM/src/Collection.cpp#L1007-L1041)

``` C#
/************************
 * Fishing
 ************************/

vectorSalmon Collection::fishing(double *fishParam)
{
	vectorSalmon fishedColl;
	double rate1SW = fishParam[0];
	double rateMSW = fishParam[1];
	double surv;
	for (unsigned i=0; i<size();++i)
	{
		if(at(i).condition(anadromous))
		{
			if(at(i).AgeSea()<1.5)
			{
				surv=runif(0.,1.);
				if(surv<rate1SW)
				{
					at(i).die();
					fishedColl.push_back(at(i));
				}
			}else{
				surv=runif(0.,1.);
				if(surv<rateMSW)
				{
					at(i).die();
					fishedColl.push_back(at(i));
				}
			}
		}
	}
	removedead();
	return fishedColl;
}
```


Alternatively, one can select individuals based on size at return:
```C#
vectorSalmon Collection::fishing(double *fishParam)
{
	vectorSalmon fishedColl;
	double rateSmall = fishParam[0];
	double rateMed = fishParam[1];
	double rateBig = fishParam[2];
	double surv;
	for (unsigned i=0; i<size();++i)
	{
		if(at(i).condition(anadromous))
		{
			if(at(i).L()<=603)
			{
				surv=runif(0.,1.);
				if(surv<rateSmall)
				{
					at(i).die();
					fishedColl.push_back(at(i));
				}
			}

                        if((at(i).L()>603)&&(at(i).L()<744))
			{
				surv=runif(0.,1.);
				if(surv<rateMed)
				{
					at(i).die();
					fishedColl.push_back(at(i));
				}
			}

                        if(at(i).L()>=744)
			{
				surv=runif(0.,1.);
				if(surv<rateBig)
				{
					at(i).die();
					fishedColl.push_back(at(i));
				}
			}

		}
	}
	removedead();
	return fishedColl;
}
```


The R function can be find [here](https://github.com/Ibasam/IBASAM/blob/0a80e276155c90c66fe19db7ad2c315796ad6f08/IBASAM/R/fishing.R)

Parameters (exploitation rate) have to be defined [here](https://github.com/Ibasam/IBASAM/blob/56756672fe28cda7a580ebb81ddac88b8faa6679/IBASAM/R/demoIbasam.R#L35-L39)
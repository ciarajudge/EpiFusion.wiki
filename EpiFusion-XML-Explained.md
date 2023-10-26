EpiFusion used Extensible Markup Language (XML) files as it's input. This file will contain the data, parameters, and priors for the program to run.

# General Structure
EpiFusion XML has 5 sections: loggers, data, analysis, parameters and priors.

## Loggers
The loggers section dictates the program output, specifically the filestem for output files (`<fileBase>`) and how often to sample from the MCMC chains (`<logEvery>`). Unless you specify a filepath in `fileBase`, the output files will be written to your working directory.


## Data
The data section is for providing case incidence data, a phylogenetic tree, and how you wish to weight their contribution to the model.

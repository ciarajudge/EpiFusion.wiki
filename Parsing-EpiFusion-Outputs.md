## What is in the output?
For each MCMC chain, EpiFusion will give you the following output files:
* betas: csv file where each row is a trajectory of rate beta sampled from the MCMC
* trajectories: csv file where each row is a daily infection trajectory sampled from the MCMC
* rt: csv file where each row is a daily Rt trajectory sampled from the MCMC
* params: txt file where each column is an MCMC parameter, and each row is an MCMC sample
* likelihoods: txt file of the posterior likelihoods from each MCMC step
* acceptance: txt file where each line logs if the MCMC step was accepted (1) or rejected (0)

## How do I interpret the output?
We have a number of useful R functions for parsing through the output which are in the '[EpiFusion_utilities.R](https://github.com/ciarajudge/EpiFusion/blob/main/EpiFusion_utilities.R)' script, to load these just run
```
source('EpiFusion_utilities.R')
```
in an R session where your working directory has this script. Someday we hope to package these functions in an R package, but for now the script has everything you should need.

# EpiFusion_utilities.R Functions
Here's a guide to all the functions in EpiFusion_utilities.R.

## Loading Functions
### `loadlikelihoods()`
* _Description:_ Loads the log likelihood values for each MCMC sample on each chain.
* _Input:_ A filepath to an EpiFusion outputs folder
* _Output:_ A list of length (number of chains), of vectors of length (number of MCMC samples per chain). The values of these vectors are the log likelihood of that chain at that MCMC sample.
```
likelihoods <- loadlikelihoods('epifusionoutputs/')
```

### `loadtrajectoriesfromfile()`
* _Description:_ Loads the trajectories contained in a trajectories csv file
* _Input:_ The name of the trajectory file and  filepath to an EpiFusion outputs folder
* _Output:_ A table of infection trajectories for one chain.
```
trajectories <- loadtrajectoriesfromfile('trajectories_chain0.csv','epifusionoutputs/')
```

### `loadtrajectoriesminusburnin()`
* _Description:_ Loads the trajectories of all chains minus the burn-in
* _Input:_ A filepath to an EpiFusion outputs folder and a proportion of each chain to discard as burn-in
* _Output:_ A table of infection trajectories across all chains and minus burn-in.
```
trajectories <- loadtrajectoriesminusburnin('epifusionoutputs/', 0.1)
```

### `loadtrajectoriesminusburninseparate()`
* _Description:_ Loads the trajectories of all chains minus the burn-in, but keeps them separate in a list
* _Input:_ A filepath to an EpiFusion outputs folder and a proportion of each chain to discard as burn-in
* _Output:_ A list of tables of infection trajectories minus burn-in, with one table per chain.
```
trajectories <- loadtrajectoriesminusburninseparate('epifusionoutputs/', 0.1)
```

### `loadrtsfromfile()`
* _Description:_ Loads the Rts contained in a rts csv file - note, these are the rts from the renewal equation method.
* _Input:_ The name of the rt file and  filepath to an EpiFusion outputs folder
* _Output:_ A table of rt trajectories for one chain.
```
rts <- loadrtsfromfile('rts_chain0.csv','epifusionoutputs/')
```

### `loadrtsminusburnin()`
* _Description:_ Loads the rts of all chains minus the burn-in - note, these are the rts from the renewal equation method
* _Input:_ A filepath to an EpiFusion outputs folder and a proportion of each chain to discard as burn-in
* _Output:_ A table of rt trajectories across all chains and minus burn-in.
```
rts <- loadrtsminusburnin('epifusionoutputs/', 0.1)
```

### `loadbetasfromfile()`
* _Description:_ Loads the betas contained in a betas csv file.
* _Input:_ The name of the beta file and  filepath to an EpiFusion outputs folder
* _Output:_ A table of beta trajectories for one chain.
```
betas <- loadbetasfromfile('betas_chain0.csv','epifusionoutputs/')
```

### `loadbetasminusburnin()`
* _Description:_ Loads the betas of all chains minus the burn-in.
* _Input:_ A filepath to an EpiFusion outputs folder and a proportion of each chain to discard as burn-in
* _Output:_ A table of beta trajectories across all chains and minus burn-in.
```
betas <- loadbetasminusburnin('epifusionoutputs/', 0.1)
```

### `loadgammasfromfile()`
* _Description:_ Loads the gammas contained in a params txt file.
* _Input:_ The name of the params file and  filepath to an EpiFusion outputs folder
* _Output:_ A vector of gamma values for one chain.
```
gammas <- loadgammasfromfile('params_chain0.csv','epifusionoutputs/')
```

### `loadgammasminusburnin()`
* _Description:_ Loads the gammas of all chains minus the burn-in.
* _Input:_ A filepath to an EpiFusion outputs folder and a proportion of each chain to discard as burn-in
* _Output:_ A vector of gamma values across all chains and minus burn-in.
```
gammas <- loadgammasminusburnin('epifusionoutputs/', 0.1)
```

### `loadbetagammartminusburnin()`
* _Description:_ Loads the rts of all chains minus the burn-in using the beta/gamma method
* _Input:_ A filepath to an EpiFusion outputs folder and a proportion of each chain to discard as burn-in
* _Output:_ A table of rt trajectories across all chains and minus burn-in.
```
rts <- loadbetagammartminusburnin('epifusionoutputs/', 0.1)
```

### `loadparamsfromfile()`
* _Description:_ Loads the parameters contained in a params txt file.
* _Input:_ The name of the params file and  filepath to an EpiFusion outputs folder
* _Output:_ A table of parameter values for one chain.
```
params <- loadparamsfromfile('params_chain0.csv','epifusionoutputs/')
```
### `loadparamsminusburnin()`
* _Description:_ Loads the parameter posteriors of all chains minus the burn-in.
* _Input:_ A filepath to an EpiFusion outputs folder and a proportion of each chain to discard as burn-in
* _Output:_ A table of parameter values across all chains and minus burn-in.
```
params <- loadparamsminusburnin('epifusionoutputs/', 0.1)
```

### `loadparamsminusburninseparate()`
* _Description:_ Loads the parameter posteriors of all chains minus the burn-in, but keeps them separate in a list.
* _Input:_ A filepath to an EpiFusion outputs folder and a proportion of each chain to discard as burn-in.
* _Output:_ A list of table of parameter values and minus burn-in, with one table per chain.
```
params <- loadparamsminusburninseparate('epifusionoutputs/', 0.1)
```

### `loadparamsseparate()`
* _Description:_ Same as `loadparamsminusburninseparate()`, but does not discard any samples as burn-in.
* _Input:_ A filepath to an EpiFusion outputs folder.
* _Output:_ A list of table of parameter values, with one table per chain.
```
params <- loadparamsseparate('epifusionoutputs/', 0.1)
```

### `loadparamfromfilebyname()`
* _Description:_ Loads the values for a specific parameter contained in a params txt file.
* _Input:_ The name of the params file, a filepath to an EpiFusion outputs folder, and the name of the parameter you are interested in.
* _Output:_ A vector of the parameter values for one chain.
```
params <- loadparamfromfilebyname('params_chain0.csv','epifusionoutputs/', 'psi')
```

### `loadparambyname()`
* _Description:_ Loads the values for a specific parameter across all chains minus the burn-in.
* _Input:_ A filepath to an EpiFusion outputs folder, and the name of the parameter you are interested in.
* _Output:_ A vector of the parameter values across all chains.
```
params <- loadparambyname('epifusionoutputs/', 'psi')
```

## Plotting Functions
### `plottrajectoriesfromtable()`
* _Description:_ Plots the infectiontrajectory posteriors from a trajectory table.
* _Input:_ A trajectory table, such as one you'd get from `loadtrajectoriesminusburnin()`, and your desired colour.
```
plottrajectoriesfromtable(trajectorytable, 'red')
```

### `addtrajectoriesfromtable()`
* _Description:_ The same as `plottrajectoriesfromtable` but doesn't call a new plot(), just adds a layer to your existing pane.
* _Input:_ A trajectory table, such as one you'd get from `loadtrajectoriesminusburnin()`, and your desired colour.
```
addtrajectoriesfromtable(trajectorytable, 'red')
```

### `plottrajectoryposteriors()`
* _Description:_ Plots the infection trajectory posteriors from an output folder path.
* _Input:_  A filepath to an EpiFusion outputs folder, a proportion of each chain to discard as burn-in, and your desired colour.
```
plottrajectoryposteriors(trajectorytable, 0.1, 'red')
```

### `addtrajectoryposteriors()`
* _Description:_ The same as `plottrajectoryposteriors`, but doesn't call a new plot(), instead adds a layer to your existing pane.
* _Input:_  A filepath to an EpiFusion outputs folder, a proportion of each chain to discard as burn-in, and your desired colour.
```
addtrajectoryposteriors(trajectorytable, 0.1, 'red')
```

### `plotrtposteriors_renewal()`
* _Description:_ Plots the rt trajectory posteriors (renewal equation method) from an output folder path.
* _Input:_  A filepath to an EpiFusion outputs folder, a proportion of each chain to discard as burn-in, and your desired colour.
```
plotrtposteriors_renewal(trajectorytable, 0.1, 'red')
```

### `addrtposteriors_renewal()`
* _Description:_ The same as `plotrtposteriors_renewal` but adds a layer instead of calling a new plot.
* _Input:_  A filepath to an EpiFusion outputs folder, a proportion of each chain to discard as burn-in, and your desired colour.
```
addrtposteriors_renewal(trajectorytable, 0.1, 'red')
```

### `plotrtfromtable_renewal()`
* _Description:_ Plots the rt posteriors from a renewal rt trajectory table.
* _Input:_ An rt trajectory table, such as one you'd get from `loadrtsminusburnin()`, and your desired colour.
```
plotrtfromtable_renewal(rttable, 'red')
```

### `addrtfromtable_renewal()`
* _Description:_ The same as `plotrtfromtable_renewal` but doesn't call a new plot(), just adds a layer.
* _Input:_ An rt trajectory table, such as one you'd get from `loadrtsminusburnin()`, and your desired colour.
```
addrtfromtable_renewal(rttable, 'red')
```

### `plotrtposteriors_betagamma()`
* _Description:_ Plots the rt trajectory posteriors (beta/gamma method) from an output folder path.
* _Input:_  A filepath to an EpiFusion outputs folder, a proportion of each chain to discard as burn-in, and your desired colour.
```
plotrtposteriors_betagamma(trajectorytable, 0.1, 'red')
```

### `addrtposteriors_betagamma()`
* _Description:_ The same as `plotrtposteriors_betagamma` but adds a layer instead of calling a new plot.
* _Input:_  A filepath to an EpiFusion outputs folder, a proportion of each chain to discard as burn-in, and your desired colour.
```
addrtposteriors_betagamma(trajectorytable, 0.1, 'red')
```

### `plotrtfromtable_betagamma()`
* _Description:_ Plots the rt posteriors from a beta/gamma rt trajectory table.
* _Input:_ An rt trajectory table, such as one you'd get from `loadbetagammartminusburnin()`, and your desired colour.
```
plotrtfromtable_betagamma(rttable, 'red')
```

### `addrtfromtable_betagamma()`
* _Description:_ The same as plotrtfromtable_betagamma but adds a layer instead of calling a new plot.
* _Input:_ An rt trajectory table, such as one you'd get from `loadbetagammartminusburnin()`, and your desired colour.
```
addrtfromtable_betagamma(rttable, 'red')
```



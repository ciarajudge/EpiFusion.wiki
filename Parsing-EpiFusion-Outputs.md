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
### loadlikelihoods()
_Description:_ Loads the log likelihood values for each MCMC sample on each chain.
_Input:_ A filepath to an EpiFusion outputs folder
-Output:_ A list of length (number of chains), of vectors of length (number of MCMC samples per chain). The values of these vectors are the log likelihood of that chain at that MCMC sample.
```
likelihoods <- loadlikelihoods('epifusionoutputs/')
```

### loadtrajectoriesfromfile()
_Description:_ Loads the trajectories contained in a trajectories csv file
_Input:_ The name of the trajectory file and  filepath to an EpiFusion outputs folder
-Output:_ A table of infection trajectories for one chain.
```
trajectories <- loadtrajectoriesfromfile('trajectories_chain0.csv','epifusionoutputs/')
```

### loadtrajectoriesminusburnin()
_Description:_ Loads the trajectories of all chains minus the burn-in
_Input:_ A filepath to an EpiFusion outputs folder and a proportion of each chain to discard as burn-in
-Output:_ A table of infection trajectories across all chains and minus burn-in.
```
trajectories <- loadtrajectoriesminusburnin('epifusionoutputs/', 0.1)
```

### loadtrajectoriesminusburninseparate()
_Description:_ Loads the trajectories of all chains minus the burn-in, but keeps them separate in a list
_Input:_ A filepath to an EpiFusion outputs folder and a proportion of each chain to discard as burn-in
-Output:_ A list of tables of infection trajectories minus burn-in, with one table per chain.
```
trajectories <- loadtrajectoriesminusburninseparate('epifusionoutputs/', 0.1)
```

### loadrtsfromfile()
_Description:_ Loads the Rts contained in a rts csv file - note, these are the rts from the renewal equation method.
_Input:_ The name of the rt file and  filepath to an EpiFusion outputs folder
-Output:_ A table of rt trajectories for one chain.
```
rts <- loadrtsfromfile('rts_chain0.csv','epifusionoutputs/')
```

### loadrtsminusburnin()
_Description:_ Loads the rts of all chains minus the burn-in - note, these are the rts from the renewal equation method
_Input:_ A filepath to an EpiFusion outputs folder and a proportion of each chain to discard as burn-in
-Output:_ A table of rt trajectories across all chains and minus burn-in.
```
rts <- loadrtsminusburnin('epifusionoutputs/', 0.1)
```

### loadbetasfromfile()
_Description:_ Loads the betas contained in a betas csv file.
_Input:_ The name of the beta file and  filepath to an EpiFusion outputs folder
-Output:_ A table of beta trajectories for one chain.
```
betas <- loadbetasfromfile('betas_chain0.csv','epifusionoutputs/')
```

### loadbetasminusburnin()
_Description:_ Loads the betas of all chains minus the burn-in.
_Input:_ A filepath to an EpiFusion outputs folder and a proportion of each chain to discard as burn-in
-Output:_ A table of beta trajectories across all chains and minus burn-in.
```
betas <- loadbetasminusburnin('epifusionoutputs/', 0.1)
```

### loadgammasfromfile()
_Description:_ Loads the gammas contained in a params txt file.
_Input:_ The name of the params file and  filepath to an EpiFusion outputs folder
-Output:_ A vector of gamma values for one chain.
```
gammas <- loadgammasfromfile('params_chain0.csv','epifusionoutputs/')
```

### loadgammasminusburnin()
_Description:_ Loads the gammas of all chains minus the burn-in.
_Input:_ A filepath to an EpiFusion outputs folder and a proportion of each chain to discard as burn-in
-Output:_ A vector of gamma trajectories across all chains and minus burn-in.
```
gammas <- loadgammasminusburnin('epifusionoutputs/', 0.1)
```

### loadbetagammartminusburnin()
_Description:_ Loads the rts of all chains minus the burn-in using the beta/gamma method
_Input:_ A filepath to an EpiFusion outputs folder and a proportion of each chain to discard as burn-in
-Output:_ A table of rt trajectories across all chains and minus burn-in.
```
rts <- loadbetagammartminusburnin('epifusionoutputs/', 0.1)
```

### loadparamsfromfile()

### loadparamsminusburnin()

### loadparamsminusburninseparate()

### loadparamsseparate()

### loadparambyname()

### loadparamfromfilebyname()

## Plotting Functions
### plottrajectoriesfromtable()

### plottrajectoryposteriors()

### addtrajectoriesfromtable()

### addtrajectoryposteriors()

### plotrtposteriors_renewal()

### addrtposteriors_renewal()

### plotrtfromtable_renewal()

### addrtfromtable_renewal()

### plotrtposteriors_betagamma()

### addrtposteriors_betagamma()

### plotrtfromtable_betagamma()

### addrtfromtable_betagamma()




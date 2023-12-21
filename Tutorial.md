This is a short tutorial to introduce you to using EpiFusion. The materials for this tutorial are in the [examples](https://github.com/ciarajudge/EpiFusion/tree/main/examples) folder of the GitHub Repository.

## 1. Download an EpiFusion jar file
Go to the [Releases](https://github.com/ciarajudge/EpiFusion/releases) page of the EpiFusion Github repo and download the [latest executable jar file](https://github.com/ciarajudge/EpiFusion/releases/download/v0.0.3/EpiFusionv0.0.3.jar). Place this file either in your working directory, or somewhere you will be able to point to from your working directory.

## 2. Download the example XML file
In the [examples](https://github.com/ciarajudge/EpiFusion/tree/main/examples) folder, you'll find an example XML file for this tutorial. It's of a simple outbreak scenario starting with one infected person, and reaching a peak of around ~4000 infected people. Download this file, which contains the data and parameter settings we will use.

<img width="678" alt="Screenshot 2023-12-20 at 12 59 47" src="https://github.com/ciarajudge/EpiFusion/assets/13772991/72dc9b5c-f54b-4c93-8aab-40416bdccc97">

## 3. Run EpiFusion
Run EpiFusion from the command line with the command:
```
java -jar EpiFusionv0.0.3.jar introduction-example.xml
```
_The jar file I name here is the latest release (v0.0.3)_

The output should look something like this, and the analysis should take around 20 minutes to run.

<img width="909" alt="Screenshot 2023-12-20 at 13 02 00" src="https://github.com/ciarajudge/EpiFusion/assets/13772991/f172abf3-aee3-4466-a3a1-960f74ba5d11">

## 4. Parse Outputs
When the run is finished, (or if you're in a rush you can find sample outputs [here](https://github.com/ciarajudge/EpiFusion/tree/main/examples/intro-example)), you should have a newly created folder called `intro-example`. This folder contains standard EpiFusion output:
* betas: csv file where each row is a trajectory of rate beta sampled from the MCMC
* trajectories: csv file where each row is a daily infection trajectory sampled from the MCMC
* rt: csv file where each row is a daily Rt trajectory sampled from the MCMC
* params: txt file where each column is an MCMC parameter, and each row is an MCMC sample
* likelihoods: txt file of the posterior likelihoods from each MCMC step
* acceptance: txt file where each line logs if the MCMC step was accepted (1) or rejected (0)
EpiFusion also makes a copy of the XML file used for the analysis inside the output folder, to prevent confusion if you are running lots of analyses.

There is an `.Rmd` file called [EpiFusion_Outputs.Rmd](https://github.com/ciarajudge/EpiFusion/blob/main/examples/EpiFusion_Outputs.Rmd) available in the examples folder that will walk you through parsing the outputs of your EpiFusion run. You will use scripts from the [EpiFusion_utilities.R](https://github.com/ciarajudge/EpiFusion/blob/main/EpiFusion_utilities.R) script, and you can also find information on parsing the output in the [Parsing EpiFusion Outputs](https://github.com/ciarajudge/EpiFusion/wiki/Parsing-EpiFusion-Outputs) section of the wiki. The Rmd file will walk you through the following steps:

### 4.1 Checking the likelihood trace
First you'll check the likelihood trace of the 4 chains run to see if they have converged and make sure they haven't gotten stuck. This does happen from time to time, but we are working on more advanced MCMC sampling techiques to prevent this.

```
outputfolder <- "intro-example/"
source("EpiFusion_utilities.R")
plotlikelihoodtrace(outputfolder)
```
<img width="860" alt="Screenshot 2023-12-20 at 13 12 50" src="https://github.com/ciarajudge/EpiFusion/assets/13772991/800c9385-98f0-4192-b94a-d419efe3042a">

Once you've seen the trace, you can set the burn-in (i.e. the proportion of each chain you want to discard)
```
burn_in <- 0.1
```

### 4.2 Plotting the infection trajectory posteriors
You'll examine and plot the infection trajectory posteriors with `plottrajectoriesfromtable()`. They'll look something like this:

```
trajectories <- loadtrajectoriesminusburnin(outputfolder, burn_in)
plottrajectoriesfromtable(trajectories, 'slateblue')
```
<img width="814" alt="Screenshot 2023-12-20 at 13 14 02" src="https://github.com/ciarajudge/EpiFusion/assets/13772991/1e938e34-e5c1-4367-82d8-42af1c1b3c4a">

### 4.3 Plotting the R(t) trajectory posteriors
You'll examine the R(t) trajectories, and compare the results of the two options for inferring R(t) - renewal equation approach, and beta/gamma approach. 
```
plotrtposteriors_renewal(outputfolder, burn_in, 'pink')
addrtposteriors_betagamma(outputfolder, burn_in, 'green')
```
<img width="799" alt="Screenshot 2023-12-20 at 13 15 42" src="https://github.com/ciarajudge/EpiFusion/assets/13772991/adc8493e-fece-43cd-b723-2ab03a4d6ce4">

### 4.4 Examining parameter posteriors
You'll load the MCMC parameter posteriors, and pick out one parameter to examine in detail.
```
psiposterior <- loadparambyname(outputfolder, burn_in, 'psi')
plot(density(psiposterior), main = 'Psi posterior sample density')
polygon(density(psiposterior), col = 'orange')
```
<img width="803" alt="Screenshot 2023-12-20 at 13 17 03" src="https://github.com/ciarajudge/EpiFusion/assets/13772991/2ccc416d-ad07-48e3-a913-916f2b3f4251">


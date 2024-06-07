This is a short tutorial to introduce you to using EpiFusion. The materials for this tutorial are in the [examples/Tutorial_1](https://github.com/ciarajudge/EpiFusion/tree/main/examples/Tutorial_1) folder of the GitHub Repository.

## 1. Download an EpiFusion jar file
Go to the [Releases](https://github.com/ciarajudge/EpiFusion/releases) page of the EpiFusion Github repo and download the [latest executable jar file](https://github.com/ciarajudge/EpiFusion/releases/tag/v0.0.4). Place this file either in your working directory, or somewhere you will be able to point to from your working directory.

## 2. Download the example XML file
In the [examples/Tutorial_1](https://github.com/ciarajudge/EpiFusion/tree/main/examples/Tutorial_1) folder, you'll find an example XML file for this tutorial called ['baseline_combined.xml'](https://github.com/ciarajudge/EpiFusion/tree/main/examples/Tutorial_1/baseline_combined.xml). It's of a simple outbreak scenario starting with one infected person, and reaching a peak of around ~3000 infected people. Download this file, which contains the data and parameter settings we will use.

<img width="783" alt="Screenshot 2024-05-15 at 15 12 28" src="https://github.com/ciarajudge/EpiFusion/assets/13772991/bf185fa7-8bc4-472a-a251-ef62ec92ffa9">

## 3. Run EpiFusion
Run EpiFusion from the command line with the command:
```
java -jar EpiFusionv0.0.4.jar baseline_combined.xml
```
_The jar file I name here is the latest release (v0.0.4)_

The output should look something like this, and the analysis should take around 15 minutes to run.

<img width="923" alt="Screenshot 2024-05-15 at 15 15 05" src="https://github.com/ciarajudge/EpiFusion/assets/13772991/824bc62b-2458-4af8-9625-566a11c91406">

## 4. Parse Outputs
When the run is finished, (or if you're in a rush you can find sample outputs [here](https://github.com/ciarajudge/EpiFusion/tree/main/examples/Tutorial_1/baseline_combined_example_results)), you should have a newly created folder called `baseline_combined_example`.

For each MCMC chain, EpiFusion will give you the following output files:
* betas: csv file where each row is a trajectory of rate beta sampled from the MCMC
* trajectories: csv file where each row is a daily infection trajectory sampled from the MCMC
* rt: csv file where each row is a daily Rt trajectory sampled from the MCMC
* params: txt file where each column is an MCMC parameter, and each row is an MCMC sample
* likelihoods: txt file of the posterior likelihoods from each MCMC step
* acceptance: txt file where each line logs the acceptance rate of steps between MCMC samples
* completed: txt file where each line logs if the particle filter step was completed or quit due to particle depletion
* positivetests (only for combined or epi-only analyses): csv file where each row is simulated case incidence by the model which was compared to the observed case incidence

EpiFusion will also save a copy of the parameter file used to the output folder, so you can remember exactly what parameters were used and to prevent confusion if you are running a lot of analyses, and a file called 'timings.txt' with the runtime in nanoseconds.

There is an `.Rmd` file called [baseline_tutorial.Rmd](https://github.com/ciarajudge/EpiFusion/blob/main/examples/Tutorial_1/baseline_tutorial.Rmd) available in the examples folder that will walk you through parsing the outputs of your EpiFusion run. You will use functions from from the [EpiFusionUtilities](https://github.com/ciarajudge/EpiFusionUtilities) package, and you can also find information on parsing the output in the [Parsing EpiFusion Outputs](https://github.com/ciarajudge/EpiFusion/wiki/Parsing-EpiFusion-Outputs) section of the wiki. The Rmd file will walk you through the following steps:

### 4.1 Loading Raw Input
The first step is to install EpiFusionUtilities from Github (if you haven't done so already).

```
devtools::install_github("https://github.com/ciarajudge/EpiFusionUtilities")
library(EpiFusionUtilities)
```

Here we load the raw results of our EpiFusion analysis into our R session. This function loads the raw posterior samples for each chain and some other information such as the number of chains etc into our session. We use the `load_raw_epifusion()` function for this, which takes a path to an output folder as it's input:

```
raw_epifusion_output <- load_raw_epifusion(outputfolder)
```
The resulting output is a large list with:
1. The number of chains
2. The number of samples per chain
3. The likelihoods of each chain at each sampled step
4. The acceptance rate of each chain between samples
5. Posterior samples of infection trajectories per chain
6. Posterior samples of rt trajectories per chain
7. Posterior samples of parameter values per chain
8. Simulated case incidence (if it's a combined or epi only analysis)

### 4.2 Plotting the Likelihood Trace

Next we will take a look at the trace plots of the chain likelihood, to check that the model has run nicely. For this we can use the `plot_likelihood_trace` function, which takes the raw epifusion object as its input.

```
plot_likelihood_trace(raw_epifusion_output)
```

Have a look at the likelihood trace for each chain run. They should start in different places but eventually converge to roughly the same value. Keep an eye out for chains getting stuck (staying at the same value for a long time). This does happen occassionally, and we are working on introducing adaptive Metropolis Hastings MCMC sampling to EpiFusion to fix this. Once you have had a look at the trace plot you can choose what proportion of each chain to discard as burn-in. EpiFusion models tend to converge relatively quickly, so the default in this document will be 10%. However, you can edit this as needed.

```
burn_in <- 0.1
```

### 4.3 Extracting the final EpiFusion posterior
Now that we have decided on the proportion of samples to discard as burn-in, we can parse the raw output into a more useful format. We do this with the `extract_posterior_epifusion()` function which takes the raw input and a proportion to discard as burn in as its arguments:

```
final_outputs <- extract_posterior_epifusion(raw_epifusion_output, burn_in)
```

This function produces infection and Rt trajectory and parameter posteriors. For the trajectories, the samples (minus the burn-in and with aggregated across chains) are provided, along with mean trajectories and 95%, 88% and 66% HPD intervals. For the parameters, the samples are provided and Rhat and Effective Sample Sizes for each parameter to help assess convergence and mixing. If you have any fixed parameters you will get a warning that says 'no variability observed in a parameter; setting batch size to 0' when you run this function. Don't worry about this - this just means it's not possible to compute an Rhat value for chains with constant equal values. However, if this comes up for an analysis with no fixed parameters, you may have convergence issues - check the likelihood trace to further examine this.

### 4.4 Plotting the trajectory posteriors
It can be difficult to get a sense for what the trajectories are really saying in table form, so let's plot them ggplot. We already have the mean and HPD intervals, which makes it easy to put them into a table and plot them. We can also do this using the [`trajectory_table()`](https://github.com/ciarajudge/EpiFusionUtilities/wiki/trajectory_table()) `EpiFusionUtilities function.

```
trajectorytable <- data.frame(Time = 1:length(final_outputs$infection_trajectories$mean_infection_trajectory),
                        Mean_Infected = final_outputs$infection_trajectories$mean_infection_trajectory,
                        Lower95_Infected = final_outputs$infection_trajectories$infection_trajectory_hpdintervals$HPD0.95$Lower,
                        Upper95_Infected = final_outputs$infection_trajectories$infection_trajectory_hpdintervals$HPD0.95$Upper,
                        Lower88_Infected = final_outputs$infection_trajectories$infection_trajectory_hpdintervals$HPD0.88$Lower,
                        Upper88_Infected = final_outputs$infection_trajectories$infection_trajectory_hpdintervals$HPD0.88$Upper,
                        Lower66_Infected = final_outputs$infection_trajectories$infection_trajectory_hpdintervals$HPD0.66$Lower,
                        Upper66_Infected = final_outputs$infection_trajectories$infection_trajectory_hpdintervals$HPD0.66$Upper,
                        Mean_Rt = final_outputs$rt_trajectories$mean_rt_trajectory,
                        Lower95_Rt = final_outputs$rt_trajectories$rt_trajectory_hpdintervals$HPD0.95$Lower,
                        Upper95_Rt = final_outputs$rt_trajectories$rt_trajectory_hpdintervals$HPD0.95$Upper,
                        Lower88_Rt = final_outputs$rt_trajectories$rt_trajectory_hpdintervals$HPD0.88$Lower,
                        Upper88_Rt = final_outputs$rt_trajectories$rt_trajectory_hpdintervals$HPD0.88$Upper,
                        Lower66_Rt = final_outputs$rt_trajectories$rt_trajectory_hpdintervals$HPD0.66$Lower,
                        Upper66_Rt = final_outputs$rt_trajectories$rt_trajectory_hpdintervals$HPD0.66$Upper)

ggplot(trajectorytable, aes(x = Time)) +
  geom_line(aes(y = Mean_Infected), col = "#2aac6d")+
  geom_ribbon(aes(ymin = Lower95_Infected, ymax = Upper95_Infected), fill = "#2aac6d", alpha = 0.3) +
  geom_ribbon(aes(ymin = Lower88_Infected, ymax = Upper88_Infected), fill = "#2aac6d", alpha = 0.3) +
  geom_ribbon(aes(ymin = Lower66_Infected, ymax = Upper66_Infected), fill = "#2aac6d", alpha = 0.3)

ggplot(trajectorytable, aes(x = Time)) +
  geom_line(aes(y = Mean_Rt), col = "#2aac6d")+
  geom_ribbon(aes(ymin = Lower95_Rt, ymax = Upper95_Rt), fill = "#2aac6d", alpha = 0.3) +
  geom_ribbon(aes(ymin = Lower88_Rt, ymax = Upper88_Rt), fill = "#2aac6d", alpha = 0.3) +
  geom_ribbon(aes(ymin = Lower66_Rt, ymax = Upper66_Rt), fill = "#2aac6d", alpha = 0.3)

```

<img width="712" alt="Screenshot 2024-06-07 at 17 03 42" src="https://github.com/ciarajudge/EpiFusion/assets/13772991/71a1a541-a720-4632-a4ec-fcfd95d28127">

<img width="705" alt="Screenshot 2024-06-07 at 17 04 01" src="https://github.com/ciarajudge/EpiFusion/assets/13772991/018d2759-a858-470f-bf4a-7a55b975c1e0">


The process of making this table manually is quite arduous - the ['trajectory_table()'](https://github.com/ciarajudge/EpiFusionUtilities/wiki/trajectory_table()) EpiFusionUtilities function can do it for you!

```
trajectorytable <- trajectory_table(final_outputs)
```


### 4.5 Examining parameter posteriors
Another interesting thing to look at are the posteriors of the parameters of the MCMC analysis. For example, let's look at the density of the `psi` genomic sampling parameter:

```
ggplot(data.frame(psi = final_outputs$parameters$psi$samples), aes(x = psi)) +
  geom_density()
```
<img width="705" alt="Screenshot 2024-06-07 at 17 05 19" src="https://github.com/ciarajudge/EpiFusion/assets/13772991/b4e49a9b-5ee4-4e02-9df1-5dee0457a471">


We can also get some other statistics for psi:

The Rhat is the gelman-rubin convergence metric, where closer to 1 indicates convergence. The threshold may vary depending on your analysis but it's traditionally recommended to try get this metric below 1.015:

```
final_outputs$parameters$psi$rhat
```

The effective sample size refers to the equivalent number of independent observations that would yield the same statistical precision as the observed data, taking into account the autocorrelation structure introduced by the markov chain. Again the goal for this can differ from analysis to analysis, but you should probably at least aim to get higher than ~100.

```
final_outputs$parameters$psi$ess
```

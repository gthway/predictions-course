# Lecture 1

## What is predictability?

- scale of precision (where does the prediction end)
- chaos (how much do things deviate)
- timescale (how well in advance can you predict)
- depends on initial conditions

Leo and Marlene's definition

- a measure of the rate of separation of initially close states
- a characteristic of the physical system itself

"Indicates the possibility of prediction (...)" - IPCC 

(Three) types of prediction

- short term, mid term, long term, extra long term
- 1st kind: short term, initial value problem
- 2nd kind: long term, boundary value problem, initial value not to be important
- combo: seasonal-decadal climate prediction


    How good are my predictions? This depends on the system's inherent predictability and the model you are using. 

    "We cannot know the predictiability of this world, but we can try to understand the predictability of something that mirrors this world."


*Predictability*: property of the system
*Prediction skill*: property of the model

- Usually what is done is not to predict the whole system but to pick one property of the system (target index) and try to predict that. That is complicated enough.

Homework: What is ERA-5?

- In simplified terms, Reanalysis is basically a numerical model that is corrected with observations. The model spits out predictions at each reanalysis time step and then nudges the predicted state towards observations (where/when they are available). So I guess, one can think of it as two ways. The gaps in a set of patchy observations are filled with physics or the physical model is corrected with observations.

- 1940 onwards


# Lecture 2

Longer term future:

It doesn't matter what the weather is now for end of the century. But what's really important is the things that drive for long-term evolution, which is how the solar radiation work, how the radiative forcing evolve, and so on. 

Good way to gauge our understanding: How do we explain predictions of 1st and 2nd kind to our friends, parents, kids?

- Boundary conditions used to be prescribed.
- Recently, new type of IPCC model simulations, emission-driven now. And the concentration of the atmosphere is now dynamic. 

S2D prediction

- initial (obsersved) climate state, typically Nov.1 of previous year.

**Ensemble members**: runs of the same model but with slightly perturbed initial condition

Bit reproducibility of climate models: same model, same boundary, same initial condition, same parameters, same machine - same outcome

**Slow variation = high memory = high predictability** - but really?

Deriving predictions from low frequency variation: make a statement about the future by using a low-frequency mode of variation. The signal will have high frequency variation and low frequency variations 

Lead time: how far into the future do I want to predict? The time between the two points: 1. start of my prediction 2. when I want to make a prediction

For the purposes of the projects: lead times - months to 6 months.

**What is a climate index?**

Two types: climate modes & climate extreme indices

Commonality between these two is that they both involve spatial/temporal averaging/aggregation.

**Data assimilation**:

Initial conditions usually for atmosphere, ocean, sea ice. 

**Hindcasts**: look at assimilation experiment and compare it to observation-based experiment. See if the model does well, where, why, and so on.

Homework: 

Think about a first idea for seasonal predictions. For statistical prediction, can do anything between 1 month and 10 years. But for dynamical prediction, has to be between 1 month and 6 months.

# Lecture 3

Climate Predictability - more intellectually engaging than technical

Slide with predictability graph --> ocean high in longer times but low in shorter times, this is because it's relative. It doesn't mean that ocean is not predictable. Ocean is actually predictable. But what we see in the graph is that the realized predictability comes from the atmosphere because the signals are much stronger.

Persistence forecast: how long does a climate state "persist" or stay, in what we are looking at, into the future? 

Regular behaviour or no change in the signal at all: carries predictability

Autocorrelation: correlation between time series --> shift the original time series by one unit of time (lag) and then compare.

In this field, correlation 0.3 or 0.4 is good enough.

Predictability and realized predictability: we may have a hypothetically high predictability from the ocean doesn't mean we have a high realized predictability when we use our models.

How quickly does the initial state separate from the predicted thing?

Red vs white noise. Red = tougher reference to beat, contains a little bit of memory.

# Lecture 6

Data assimilation:

Model vs observations: 
- sparse vs global coverage
- correct bias

In general, it is interpolation, extrapolation, or smoothing, which resolves the question I had before.

Precipitation in ERA-5 is prognostic. Precip observation is in general very bad. 

Hindcast is exactly a forecast but in the past. "Hindcast is pretending to be a forecast."

Filtering step in data assimilation continues the hindcast step. But I should not think about these two as same thing or compare them too much. In concept they are similar but they are for different purposes or practically they are for different things.

The art in data assimilation is how do I write my uncertainties and how do I combine them. 

# Lecture 7

Summary assimilation and initialization
- Assimilation - constrains the model with observations
- Initialization - give the analysis to the model and let it run freely

Restart file - simulation results are saved into a restart file (in case things go wrong), the model stops and then starts again from this snapshot saved into the restart file.

The model is not necessarily better at shorter lead times.

Why not start directly from observations?
- models have biases
- drift, rubber band analogy, refer to the SST bias figure, if you start the model with ERA5 obs in a cold region, the model will cool rapidly, because it likes to go back to its own preferred state.

How quickly the drift happens depend on the variable we are looking at / How long the model stays outside of its comfortable zone

In the initialization shock slide
- looking at shorter/longer lead time depends on the shock/drifting, 

In decadal systems, assimilation scheme - different, assimilate ocean which does not necessarily happen in seasonal system

Three time dimensions in the bias
- lead time, initialization month, initialization year
- jan initialization and march initialization in 1990 are different
- initializations in 1990 and 2020 are different

non-stationary model drift - drift correction subject to the trend of the bias

Analog forecasts --> 35 year windows, completely arbitrary, 

ACC, MSESS --> deterministic skills

Probabilistic skills - one of them - Brier Skill Score

What is the role of the global warming trend????
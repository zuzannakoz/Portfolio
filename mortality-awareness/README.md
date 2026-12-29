# Mortality Awareness: Bayesian Analysis in R

## Goal
To examine how mortality awareness affects cognitive effort, and whether
this depends on hedonic vs. eudaimonic activation or time perception.

## Data
Wu, Jingshan (2025). *The Allocation of Limited Life Resources: The Impact of
Mortality Awareness and Happiness Orientation on Cognitive Effort*.
Mendeley Data, V1. https://data.mendeley.com/datasets/r734424dy2/1
Licence: CC BY 4.0. In this project, the categorical variables were recoded
to numbers and interaction terms were added.

## Variables
| Variable | Role | Description |
|---|---|---|
| CE | Dependent | Cognitive effort: number of high-effort choices (out of 15) |
| MA | Predictor | 1 = mortality salience, 0 = toothache salience (control) |
| HO | Moderator | 1 = hedonic activation, 0 = eudaimonic activation |
| TP | Predictor | Subjective time perception (line-marking task) |
| SLE | Control | Subjective life expectancy |
| MA × HO | Interaction | Does the effect of MA depend on the activation type? |
| MA × TP | Interaction | Does the effect of MA depend on time perception? |

## Methods
- Data preparation (dplyr)
- Bayesian linear regression
- Gibbs sampling loop implemented manually (20,000 burn-in and
  100,000 main iterations), compared with `MCMCregress`
- Posterior summaries and HPD intervals (coda)
- Model comparison using marginal likelihood (Chib's method)

## Conclusions
- The effect of mortality awareness depends on the type of activation
  (MA × HO interaction).
- Under eudaimonic activation, mortality awareness was associated with
  clearly higher effort (about +4.3 choices).
- Under hedonic activation, the change was small (about +0.3 choices).
- The MA × TP interaction did not play an important role, so the results
  do not show that the effect of mortality awareness depends on time
  perception.

# Well Testing & Pressure Transient Analysis (PTA)



## Overview
This repository contains data and calculations for conducting **Well Testing** and **Pressure Transient Analysis (PTA)** on reservoir wells. By analyzing pressure variations over time during varying production states, this project evaluates critical reservoir characteristics and assesses the condition of the wellbore. 

The analysis is based on theoretical well testing tutorials and applies standard industry techniques to estimate key parameters such as formation permeability, skin factor, and initial reservoir pressure.

## Project Objectives
* Analyze pressure vs. time data from specific well testing tutorials.
* Evaluate **Pressure Drawdown** and **Pressure Buildup** tests.
* Calculate formation permeability ($k$) and wellbore skin factor ($S$).
* Determine the extrapolated initial reservoir pressure ($p^*$ or $p_i$) using Horner plots.
* 

## Methodologies & Models Implemented

This project utilizes fundamental reservoir engineering equations to interpret transient pressure data:

### 1. Semi-Log Analysis (MDH Plot)
Used primarily for drawdown testing to find the slope ($m$) of the middle time region (MTR) on a semi-log plot of flowing pressure ($P_{wf}$) vs. time ($t$).
Permeability ($k$) is calculated as:
$$k = \frac{162.6 q B \mu}{m h}$$
Skin factor ($S$) is derived from the 1-hour pressure intercept ($p_{1hr}$):
$$S = 1.1513 \left[ \frac{p_{i} - p_{1hr}}{m} - \log\left(\frac{k}{\phi \mu c_t r_w^2}\right) + 3.23 \right]$$

### 2. Buildup Analysis (Horner Plot)
Used when a well is shut-in after a period of production ($t_p$). It plots shut-in pressure ($P_{ws}$) against the dimensionless Horner Time Ratio:
$$\text{Horner Time} = \frac{t_p + \Delta t}{\Delta t}$$
Extrapolating the straight line of the MTR to a Horner time of 1 (infinite shut-in time) yields the initial/average reservoir pressure ($p^*$).

### 3. Type Curve & Derivative Plot Analysis (Bourdet)
Utilizes the pressure derivative ($\Delta P'$) on a log-log scale to easily identify flow regimes (wellbore storage, radial flow, boundary effects) which might be obscured in standard semi-log plots.

## Repository Structure & Data

The dataset consists of CSV files containing time and pressure test data:

* **`Well_testing.xlsx - Tutorial.csv`**: Contains the primary time ($t$ or $\Delta t$) and bottom-hole pressure ($P_{wf}$ or $P_{ws}$) data for the first well testing tutorial. Used to generate baseline semi-log and Cartesian plots.
* **`Well_testing.xlsx - Tutorial (2).csv`**: Contains supplementary test data, potentially covering a secondary case study, extended buildup data for Horner plotting, or derivative calculation inputs for log-log analysis.

## Key Parameters Evaluated
*(Note: Replace with actual calculated values from your data)*
* **Permeability ($k$):** Evaluated from the MTR slope.
* **Skin Factor ($S$):** Positive values indicate formation damage; negative values indicate stimulation.
* **Wellbore Storage ($C$):** Identified from the early time region (ETR) unit-slope line.

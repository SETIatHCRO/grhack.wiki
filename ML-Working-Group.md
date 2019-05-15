# Areas to Investigate
1. Requirements for Data
2. How to serve data to public (sigmf-torrent)
3. How do we process in real-time
4. How do we visualize for bipeds
5. How to we design our ML solution (see below)

# Goal
Utilize a multi-stage pipeline on raw IQ data in order to better filter, store less data, and hopefully find ET in the fire-hose of raw data.
# Premise
### Best Signal Differentiators for ET
#### Localization (Best)
We are only interested in extra-terrestrial signals. Terrestrial interferers should be filtered out. This will only leave signals from satellites or martians or deep space origins.
#### Doppler (Better)
We expect [technosignatures](https://en.wikipedia.org/wiki/Technosignature) to have very low doppler (how low) that should differentiate them from interferes.
#### "Narrow" Bandwidth

# Proposed ML Pipeline
#### Stage 0 Data Reduction
FFT, threshold based on power => classify as HAS_POWER or NOISE. if HAS_POWER send to Stage 1
#### Stage 1 Anomaly Classifier
Small neural net => classify as  ABNORMAL or TYPICAL. if ABNORMAL send to Stage 2
#### Stage 2 Isolate signals
Network to draw boxes around signals => frequency shifts => Filter  => Downsample => send to Stage 3
#### Stage 3 Terrestrial Classifier
Classify signals as being from WITHIN THE SOLAR SYSTEM or EXTRASOLAR
# Proposed Experiments
For each of the following 5 experiments, we plan on using 4 different antennas recorded on a X310 w/dual twinrx daughterboards.
* All four pointed to:
  * Calibration
  * Satellite
  * RF Source
  * Random star
* Four pointing in different directions:
  * Calibration
  * satellite
  * RF sources
  * Random star
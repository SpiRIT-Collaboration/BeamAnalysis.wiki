Here we discuss macros used to determine parameters for configuration.

- **aoqByRun.C**
This macro looks over a range of reconstructed runs, and is used to determine fine corrections to the TOF offset supplied in ridf_events.csv. The goal AoQ (mass to charge ratio) must be supplied, as well as a range of AoQ that the isotope of interest should be in. Currently, this is only useful for fine-tuning the TOF offset, and a preliminary guess has to found manually to start the process. For 132Sn, I've used 280 ns as the initial TOF offset.

- **makeTSUM.C**
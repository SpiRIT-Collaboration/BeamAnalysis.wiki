Here we discuss macros used to determine parameters for configuration.

- **aoqByRun.C**
This macro looks over a range of reconstructed runs, and is used to determine fine corrections to the TOF offset supplied in ridf_events.csv. The goal AoQ (mass to charge ratio) must be supplied, as well as a range of AoQ that the isotope of interest should be in. Currently, this is only useful for fine-tuning the TOF offset, and a preliminary guess has to found manually to start the process. For 132Sn, I've used 280 ns as the initial TOF offset.

- **makeTSUM.C**
This macro finds reasonable values to put in the "BigRIPSPPAC" configuration file, for the four columns: txsum_min, txsum_max, tysum_min, tysum_max. For TxSum and TySum, the minimum and maximum are chosen to be within three standard deviations of the main peak. We should expect that the peak with the highest TSum value should correspond to events with a single particle. Smaller values of TSum can indicate a second particle coming through the detector. If there are multiple peaks in the TSum spectra, there could be problems fitting the correct peak. For this reason, the macro saves png figures of the TSum spectra to allow manual inspection. In the event that the main peak is not contained within the histogram, the range should be broadened. In the event of multiple peaks, the range should be tightened around the main peak. The macro outputs a csv file with the results of the fit, including a suggestion for the max and min for tx and ty sum. This TSUM gate is important to set correctly, as a modified version of "TArtCalibPPAC.cc" uses these values to fill in missing information.

- **Determining IC configuration file**
This is not currently done by macro. The procedure needs to be documented. For our experiment, It seems that four values may need adjustment: ch2mev_0, ch2mev_1, zcoef_0, zcoef_1. These need only be changed for F7IC.

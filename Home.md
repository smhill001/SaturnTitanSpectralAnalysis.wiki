Welcome to the SaturnTitanSpectralAnalysis wiki!

This repo was created to contain the relatively small number of specialty codes developed for Saturn and Titan spectral analysis. None of these codes are in anything like good shape.  However, the small size makes this a candidate pilot for small, planet-specific (target-specific) repos of specialty processing code for spectroscopy. There are only five spectral observations for Saturn and Titan:
* 19961102UT - SBO 0.6 m telescope, NIR, disk, rings, and Titan separately
* 19961106UT - SBO 0.6 m telescope, VIS, disk, rings, and Titan separately
* 20130612UT - C8 0.2 m telescope, NIR + VIS, combined disk and rings, Titan separate
* 20140629UT - Pentax 0.032 m lens, NIR + VIS, combined disk and rings, no Titan?
* 20180913UT - Pentax 0.032 m lens, VIS only, combined disk and rings, low SNR Titan

The 1996 observations were processed using antique IDL codes. But both the resulting 1D spectra as text files and the FITS files still exist and so could be reprocessed from any stage.
The 2013 and 2014 1D data were extracted using RSPEC and then all further processing was done by individual, date-specific Python scripts.
The 2018 data has not yet been processed, but could use the most up to date libraries and metadata embedded in the FITS files.
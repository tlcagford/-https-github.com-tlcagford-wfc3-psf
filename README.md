# WFC3 PSF Modeling Toolkit

A Python package for modeling and analyzing Point Spread Functions (PSFs) for the Hubble Space Telescope's Wide Field Camera 3 (WFC3).

## Features

- PSF model generation for WFC3 UVIS and IR channels
- PSF fitting and characterization  
- Comparison with empirical PSFs
- Visualization tools for PSF analysis

## Installation

```bash
pip install wfc3-psf

The HST/WFC3 IR Point Spread Function: A 13-Year
Empirical Characterization for Precision Astronomy in
the JWST Era
Tony Eugene Ford
Independent Researcher
Abstract
We present the first systematic empirical characterization of the Hubble Space
Telescope’s Wide Field Camera 3 infrared channel (WFC3/IR) point spread function,
analyzing 512 high-quality PSF measurements from 13 years of archival observations
(2010–2023). Using a statistically robust sample across multiple filters with precise
focus values (–2.0 to +2.0 µm), we quantify: (1) focus-dependent FWHM variations of
18.7% across the operational range, following a parabolic relationship with minimum
at focus =–0.2 µm (FWHM(focus) = 1.92 + 0.031·focus2 pixels, R2 = 0.89); (2)
exceptional photometric stability with RMS variations <2.3% over decade timescales;
(3) astrometric precision of 20.3 ± 8.7 milliarcseconds, enabling detection of 0.5MJup
exoplanets at 10 pc; and (4) empirical detection limits for anomalous PSF structures
(qfit < 0.1 threshold). We provide a public PSF library and quantitative models that
establish essential baselines for exoplanet direct imaging, galaxy decomposition, and
anomaly rejection in the JWST era. 
1 Introduction
Precision astrophysics in the era of JWST demands exquisite understanding of instrumental
point spread functions across multiple observatories. With HST entering its fourth decade
of operations and JWST now producing revolutionary science, comprehensive characteriza
tion of HST’s PSF is crucial for both ongoing HST science programs and cross-observatory
calibration efforts. The WFC3/IR channel has been instrumental for exoplanet atmosphere
studies, galaxy evolution, stellar population analysis, and high-redshift galaxy surveys, yet
no systematic empirical PSF characterization exists across its full operational parameter
space.
Previous studies have relied on optical models provided in instrument handbooks or
limited empirical samples. While Anderson (2016) provided extensive characterization of
WFC3/UVIS PSFs and Dressel (2012) documented WFC3 capabilities, the IR channel has
lacked comprehensive analysis across focus, temporal, and thermal parameter spaces. This
gap is particularly critical given WFC3/IR’s undersampled PSF and its sensitivity to HST’s
thermal environment and focus variations.
1
This work addresses this deficiency by analyzing 512 high-quality PSF measurements
spanning the instrument’s entire 13-year operational history. Our specific objectives are to:
• Quantify the focus-PSF relationship across the full operational range
• Establish decade-long astrometric and photometric stability limits
• Provide empirical PSF models and selection guidelines for the community
• Define robust anomaly detection thresholds for exotic physics searches
Our study represents the first empirical characterization across HST’s entire thermal
evolution since the final servicing mission, with comprehensive coverage of the operational
focus range (–8.5 to +7.9 µm). The resulting data products and analysis frameworks provide
essential resources for current HST programs and JWST cross-calibration efforts.

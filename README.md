# Computer-Vision-Guided-LIBS-for-Automated-Lead-Screening-of-Recycled-Wood
Experimental LIBS spectra dataset supporting the automated Pb screening of recycled wood

This repository contains the experimental Laser-Induced Breakdown Spectroscopy (LIBS) datasets supporting the manuscript Computer Vision-Guided LIBS for Automated Lead Screening of Recycled Wood.

# Experimental Data
The datasets were acquired using an automated computer vision-guided LIBS system developed for qualitative lead (Pb) screening of recycled wood fragments on a moving conveyor.

The experimental evaluation involved 50 wood fragments, including 10 classified as Pb-positive according to X-ray fluorescence (XRF) measurements.

Two experimental protocols were investigated:


# Random-Placement Protocol
Wood fragments were randomly repositioned between conveyor cycles, introducing variations in sample position and orientation.

Five cycles were performed, containing 46, 48, 48, 48, and 49 successfully acquired LIBS spectra, respectively.

# Fixed-Placement Protocol
The same 50 wood fragments were maintained at fixed positions over five consecutive conveyor cycles.

Each cycle contains 50 acquired LIBS spectra.


# Data Format
Each experimental cycle contains two files:
. cycle_X_spectra.npz — NumPy archive containing the wavelength axis (wavell) and spectral intensity array (intarray).
. cycle_X_true_values.txt — XRF-based reference labels corresponding to the acquired spectra.

Each row of intarray corresponds to one line in the associated TXT file, preserving the acquisition order.

In the TXT files:
. 0 indicates an XRF-negative fragment.
. Identifiers such as A1, B2, and C3 indicate XRF-positive fragments.

The datasets contain the acquired LIBS spectra and their corresponding reference classifications. The computer vision image dataset and source code are not included in this repository.


# Experimental Conditions
. Laser wavelength: 1064 nm;
. Pulse energy: 48.9 mJ;
. Laser repetition-rate setting: 20 Hz;
. Analytical laser pulses: one per selected fragment per conveyor cycle;
. Conveyor velocity: 16.6 cm/s;
. Spectrometer wavelength range: 330.98–488.76 nm;
. Spectrometer integration time: 1.05 ms;


# Reference
. Computer Vision-Guided LIBS for Automated Lead Screening of Recycled Wood.

Full bibliographic information will be added upon publication.

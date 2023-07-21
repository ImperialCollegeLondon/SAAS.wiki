1. Datafiles into hdf file: 

***

2. Wavenumber Calibration


***

3. Intensity Calibration
  * Interpolate calibration certificate:
    * for each pair of standard lamp spectra  
    * interpolate the calibration certificate to the number of data points in the standard lamp spectrum
    * this needs to be on the photons per wavenumber scale
      * so may need to convert certificate data
    * display a plot of the original certificate data points and the interpolated curve for a sanity check
    * save the interpolated curve as a dataset into the hdf group for the spectrum (See plan for location)
  * Filter the before and after standard lamp spectra:
    * Open a new window with the spectrum and filter options
      * plot the spectrum and filter curve
      * when user happy, save the filtered spectrum as a new dataset
    * Plot the before and after filtered standard lamp spectra and their average filtered spectrum in a window
      * get the user to select which will be used for the intensity calibration (default: average)
      * maybe add help notes here to aid with descision

***
4. Match Information
***
5. Display Information
***
6. Define Common Intensity Scale
***
7. Exclude Problem Lines
***
8. Run Calculation for Transition Probabilities
***
9. Self-absorbtion Tests
***
10. Output Results
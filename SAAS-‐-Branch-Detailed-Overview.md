1. Datafiles into hdf file: 

2. Wavenumber Calibration

3. Intensity Calibration
  * Interpolate calibration certificate:
    * for each pair of standard lamp spectra  
    * interpolate the calibration certificate to the number of data points in the standard lamp spectrum
    * this needs to be on the photons per wavenumber scale
      * so may need to convert certificate data
    * display a plot of the original certificate data points and the interpolated curve for a sanity check
    * save the interpolated curve into the hdf group for the spectrum (See plan for location)
4. Match Information

5. Display Information

6. Define Common Intensity Scale

7. Exclude Problem Lines

8. Run Calculation for Transition Probabilities

9. Self-absorbtion Tests

10. Output Results
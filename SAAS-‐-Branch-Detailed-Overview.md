1. Datafiles into hdf file: 
  * this should be a wizard
  * Create new hdf file
    * get user to define save location and save name for file
  * get user to select the following files:
    * main spectra
    * standard lamp spectra
    * calibration ceritifcate data
    * .lin file for the main spectrum
    * calculated A values
    * previously measured lines
    * energy levels
    * Refer for the hdf file structure for what is needed from each file, what the columns are and what metadata should be saved
  * column headers will be specified in first row of the CSVs for some of the files (e.g. previous lines, calculated lines, energy levels)
    * users can then add extra columns as well if they would like
    * needs to be a sanity check here to:
      * ensure each column has a name
      * the key columns needed by the program are present
  * runs sanity checks for all of these files as they are imported to make sure they conform to the standards set out in the documentation and then flag up if something isn't right to the user

***

2. Wavenumber Calibration
  * If the wavecorr is in the xgremlin .lin then apply it to the wavenumbers, if not then don't and you can't have the blended line functionality
  * save the calibrated wavenumber as a new column in the linelist dataset

***

2a. Blended line seperation 
  * user right clicks on a plot with a blended feature and selects "blended line" or something like that
    * only available if wavecorr in the linelist metadata is not zero
  * opens a new window
    * plot the section of spectrum with these two lines in
    * get user to input the Ritz wavenumbers of the two features
    * also to select which line they want the intensity of (selection box next to each Ritz wavenumber)
    * calculate the intensity of the selected line
    * update the linelist dataset
      * include the flag that says blended feature
      * also include updated uncertainty for this intensity? or will the flag be enough in the final calculation?

***

3. Intensity Calibration
  * Interpolate calibration certificate:
    * interpolate the calibration certificate to the number of data points in the standard lamp spectrum
    * this needs to be on the photons per wavenumber scale
      * original certificate data in W per cm^-2 sr^-1 nm^-1
      * so will need to convert certificate data 
        * this is original data * wavelength^3
        * save this as a new column in the calibration certificate dataset
        * will also need to convert the wavelengths of the certificate to wavenumber
          * save as another column in the dataset
    * display a plot of the original certificate data points and the interpolated curve for a sanity check
    * save the interpolated curve as a dataset into the hdf group for the spectrum (See plan for location)
  * Filter the before and after standard lamp spectra:    
    * Take the average of the before and after standard lamp spectra  
    * First, filter the spectrum to match resolution of the spectrometer used for the calibration. This step is not necessary if the spectrum is a pure continuum.
      * interpolate the spectrum onto a wavelength scale, keeping the number of points similar
      * Filter the spectrum with two boxcars, corresponding to the input and exit slit of the spectrometer used for the calibration. For PTB, this is roughly 0.92 nm and 0.46 nm, determined from the profile of Lyman-alpha.
      * interpolate the spectrum back onto the original wavenumber scale
    * Open a new window with the spectrum and filter options. (Gaussian filters to reduce noise)
      * plot the spectrum and filter curve
      * when user happy, save the filtered spectrum as a new dataset
    * Plot the before and after filtered standard lamp spectra and their average filtered spectrum in a window
      * get the user to select which will be used for the intensity calibration (default: average)
      * maybe add help notes here to aid with descision
      * add something to the metadata for the main linelist to record which was chosen - maybe with a note?
  * Generate the response curve:
    * R = observed spectrum / interpolated calibration certificate data
    * save this response curve as new dataset
    * plot the filtered standard lamp spectrum, the interpolated calibration certificate data and the response curve for a sanity check.
  * Apply the response curve to the linelist datafile:
    * each wn in the linelist needs to correspond to a datapoint in the response curve, but the linelist doesn't have regular spacing like the response curve.
      * therefore need to stackoverflow a method for interpolating from a regular to an irregular grid.
    * this gives the R for each wavenumber in the linelist
    * Calibrate the equivalent widths in the linelist:
      * divide the original EW by the response curve value, R, for that wavenumber
    * add these as a column to the linelist datafile


***
4. Match Information
  * match the calcuated lines to the calibrated observed linelist dataset
    * have the user set the matching tolerance
    * flag any lines that have multiple matches and get the user to decide on identifications
      * maybe suggest a change of matching tolerance of there are a a lot of multiply identified lines
  * match the previously observed lines to the calibrated observed linelist dataset
  * then have a full calibrated linelist for the spectrum with matched calculated and previously observed lines
  * when displaying this dataset, will need to make it editable
  * consider what are potential issues with the linelist (e.g. snr 50 line w/ log(gf) = -7.9) and how to flag them up
  * this gives an identified linelist for each spectrum in the analysis

***
5. Display Information
  * energy levels and their info
    * when a level is clicked on, then display all of the lines that have that upper level
  * plots of each line in each spectrum
    * if line not found in spectrum, then blank plot
    * plot the line, the voigt fit from the .lin parameters and the residual from that.
  * table with all of the lines in each spectrum
    * line wavenumber, then the spectrum as a header and then snr in that spectrum



***
6. Define Common Intensity Scale
  * User selects a reference line 
    * this should be a strong line in as many spectra as possible
  * set the EW of this reference line to a large number, e.g. 1000
  * scale the EW of every other line to that 
    * multiply each EW by 1000/(strong line EW)
  * Calculate uncertainty of lines
    * Calculate statistical uncertainty from eqn 10 of Sikstrom et al: 1.5/((SNR).sqrt(n))
      * n is no. points per FWHM = FWHM / resolution 
    * Calculate calibration uncertainty 
      * Find the strongest line from that upper level in the spectrum
      * Calculate the wavenumber separation of the line of interest from the strongest line
      * Divide wavenumber separation by total width of spectrum
      * Calculate calibration uncertainty across whole spectrum from repeated measurements of the calibration and the uncertainty from the calibration certificate
      * Multiply the wavenumber separation by the calibration uncertainty across the whole spectrum
    * Total uncertainty is quadrature sum of statistical and calibration uncertainty
  * What happens if the strong line is not in all spectra?
    * Select a transfer line that is present in both the spectrum without the reference line (transfer spectrum) and in spectra with the reference line.
    * Calculate the weighted average intensity for this line from all the spectra that are rescaled using the reference line.
      * Weighting factor is 1/(unc**2).
      * Limit the weighting so that strong lines do not have too large an effect on the result - pybranch sets a limit so that all lines with an uncertainty of <6% (1/(2*0.06^2)) get the same weight.
    * Multiply all lines in the transfer spectrum by the weighted average intensity of the transfer line divided by the the intensity of the line in the transfer spectrum.
    * The uncertainty of the transfer line in the transfer spectrum is the quadrature sum of the uncertaity of its uncertainty in that spectrum and the uncertainty of the weighted average.
    * The uncertainty of the other lines in the transfer spectrum is the quadrature sum of its uncertainty in that spectrum and the uncertainty of the transfer line in the transfer spectrum.
    
***
7. Exclude Problem Lines
  * click on the line plot to exclude it from the calculation
    * grey out the plot to highlight that it is not being used
    * have option for adding a comment why the line was excluded?
  * will need to put a flag in the linelist for that line, showing it was removed
  
***
8. Run Calculation for Transition Probabilities
  *  Calculate weighted average of scaled intensities
     * Weighting factor is 1/(unc**2)
     * Limit the weighting so that strong lines do not have too large an effect on the result. pybranch sets a limit so that all lines with an uncertainty of <6% (1/(2*0.06^2)), get the same weight.
     * Uncertainty is sqrt(1/sum(weights)). Calibration uncertainty is included in the individual measurement uncertainties.
  * Calculate residuals
     * Find all the lines in the calculations involving the upper level
     * The residual is the sum of all the lines that are not observed and multiply by the theoretical lifetime
     * Assign an uncertainty of 50 % to the residual.

***

10. Self-absorption Tests 
  * Plot branching fraction of strongest line as a function of current

***
11. Output Results
  * This will be a menu option
  * Could allow user to select which columns to output
    * but maybe want to force certain data to be outputted with results as standard e.g. which spectra were used for each TP
  * Output to CSV to begin with
    * can have other formats later
      * e.g machine readable tables, latex tables etc.

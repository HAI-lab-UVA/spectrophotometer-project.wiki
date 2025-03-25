# Signal Processing Literature Review

## Exploring Smartphone-based Spectrophotometry for Nutrient Identification and Quantification (Balch et al., 2024)

- Methodology
    
    1. Select consistent region of interest (ROI)

    2. Use ImageJ to calculate intensity profile px vs. gray value (intensity)

    3. Using calibration image of CFL bulb and blank sample, fit a linear equation to labeled pixel positions of known emission peaks of CFL (436.6, 487.7, 546.5, 611.6)

    4. Result is a linear equation that maps x-axis of px to wavelengths

    5. To obtain absorbance at each wavelength, using Beer-Lambert Law for absorbance and intensity.

## [DIY Spectrometer Analyzer (Kousheek, 2022)](https://github.com/kousheekc/DIY-Spectrometer-Analyser)

- Python program - very simple (62 lines)

- Methodology

    1. Opens video capture

    2. User selects ROI, which gets cropped into image

    3. RGB, mean of RGB of image is extracted and plotted

- Relation to Balch, et al. (2024)

    - The mean of the pixels is the "intensity profile"

    - Still need a calibration image to map the known peaks to the extracted peaks

# Next Steps

- Clearer image = clearer RGB values

    - Improving image quality leads to better results?

- Make sure the calibration image matches with commercial spectrometer results

- Make sure that the final absorbance is correct - compare to commercial spectrometer & possibly adjust linear equation as needed

    - Dynamically adjusting linear equation?
    
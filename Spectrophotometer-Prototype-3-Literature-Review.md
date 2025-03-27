# Spectrophotometer Prototype 3 Literature Review

## [Smartphone spectrometer for colorimetric biosensing](https://pubs.rsc.org/en/content/articlehtml/2016/an/c5an02508g)
![image](https://github.com/user-attachments/assets/2f84866c-9c0b-4ba9-8396-a61962057257)

* Prototype has camera flash go through sample solution inside a cuvette and uses a CD as a grating and mirror to send diffracted light back into camera

* Simple design still proved comparable to standard plate readers in performace

* Limit of Detection was used as a viable metric in this study to evaluate the limits of this design

## [Recent Developments in Smartphone Spectrometer Sample Analysis](https://ieeexplore.ieee.org/abstract/document/9415173)
![image](https://github.com/user-attachments/assets/25680563-dc7c-4adc-acaa-164fa437309c)

* From my searches, it seems most spectrophotometer/spectrometer designs that use a smartphone's flash commonly use optical fiber bundles to remove stray illumination from the flash and allow more design flexiblity

* The most effective way to potentially make a spectrophotometer device that uses smartphone flash may be to use fiber optic cables to allow a flow of light into specific parts of a design no matter the exact dimensions or placement of the smartphones flashlight or camera, but I believe this goes against our main goal with a new prototype of being slightly more accessible

## [A Low-Cost Dual-Beam Smartphone Visible Spectrometer](https://pubs.acs.org/doi/10.1021/acs.jchemed.2c00642)
<img width="439" alt="Screenshot 2025-03-26 at 3 55 45 PM" src="https://github.com/user-attachments/assets/a9f0be5d-cd82-4963-a81a-0ac5dc84b3d3" />

* Prototype had a modular design that could accomodate different phones by implementing a unique smartphone mount for the light collection and sample holder modules of the design to attach to

* Modules for light collection and sample holding were simply snapped together using magnets 

* This design used an RGBW LED as a light source, which runs contrary to our design goal of removing the need of an individual LED as a light source, but they noticibly measured the spectra of their red, green, and blue lasers to evaluate Full Width Half Max measurements of the smartphone and better define accuracy/resolution during expirimentation

* A 'dark' image with no incident light was used during processing to better define a dark background signal to be subtracted from the measurement signal

* The moving average of 10 sequential images would be used for analysis in the app and this was said to reduce the effects of transient noise

* .stl files, along with iOS and android applications were included as part of the supporting information


## [Sunlight based handheld smartphone spectrometer](https://www.sciencedirect.com/science/article/pii/S0956566319307110)
![image](https://github.com/user-attachments/assets/69283643-f10d-461e-90ec-4df97aadf768)

*  Uses sunlight as the illumination source, which has a more uniformly distributed spectrum in the visible light band compared to those of the white LED and halogen light sources

* Still uses a DVD as a diffraction grating sending light to the phone's camera

* Monochrome photos were taken in order to get a higher spectral resolution of 0.276 nm/pixel and to prevent color overlapping, but it was especially important to calibrate the spectrum for an analysis by using 450 nm, 532 nm and 650 nm wavelength laser diodes as references going into linear fitting for establishing a wavelength-pixel relation

* When a signal of ~550nm in wavelength was to be measured, LED and Halogen bulbs demonstrated lower Signal-to-Noise ratios compared to using sunlight as a light source

* Deviations of less than 5% were seen when comparing concentration measurments of Rhodamine 6G dye across times from 9am to 4pm and in sunny or cloudy weather

* Device design was validated by successfully identifying avian influenza virus H7N9


***

## Next Steps

- Accessiblity
> It is difficult to precisely identify the benefit to accessiblity of using a smartphone's own camera flash as a light source. Although the design presented in "Smartphone spectrometer for colorimetric biosensing" was tested with varying phones to compare flashlight spectra, it was unclear what adjustments were necessary to test between different phones. Notably the spectra of the HTC Sensation XE and iPhone 5 were compared, but these phones had significant differences in the distance from their flashlights to their cameras and did not have their flashlights on the same side of the phone either. This detail does not seem to be elaborated on. It might be easier to verify by simply building this prototype.

> Spectrophotometer designs seem to trend towards using light sources different from camera flash in order to remove concerns over accessiblity between phones and isolating signals from the illumination caused by the flash. 

> I believe it is more worthwhile investigating using sunlight as a light source considering it removes the need of an additional LED light source and removes the design challenge of working around isolating signals from flash while giving more evenly distributed incident light source spectrum. 

- Additional Signal Processing Notes
> It would be good to consider subtracting dark background signals from analysis

> It would be good to evaluate the exact benefit of implementing moving averages to the signal processing pipeline for analysis

> Using Monochrome images during analysis may be worth looking into for bonuses in resolution 
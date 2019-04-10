---
**Disclaimer**: *The material used in the tutorial, including analysis, figures, and results is produced by Rino Salman, PhD student at Earth Observatory of Singapore, in collaboration with postdoc scholars and faculty members at EOS. Rino will submit this study soon to a journal for publication. Please do not use the material shown in this tutorial for your work/take permission from the author of this study for using the material.*

---

### Introduction

This tutorial showcases the application of Sentinel 1 Single Look Complex (SLC) data for studying ground movement during the 2018 Lombok earthquake, when a shallow earthquake series of magnitude 4.0 to 6.9 occurred in the northern region of Lombok, eastern Indonesia from July to December 2018 (Figure 1). 

The earthquake series started with a Mw 6.4 on 28 July, followed by 18 M >4 events in the following one week. Eight days later, a second stronger earthquake of Mw 6.9 occurred ~30 km to the west of Lombok, followed by 51 M >4 events in the following two weeks, with the largest one of Mw 5.9 that occurred on 9 August. Following these numerous events, two earthquakes of Mw 6.3 and 6.9 with a time lag of ~10 hours occurred ~60 km to the east on 19 August. The prior two earthquakes were followed by more than 50 M >4 events until 26 December 2018. 

The epicenter locations of the M >6 events, based on the U.S. Geological Survey (USGS) National Earthquake Information Center catalog, are located at areas that are mostly made of volcanic rocks: lahar, tuffs, and other volcanic deposits of active Mount Rinjani (Manga et al., 1994; Ganas et al., 2018). Many local residences are built on these volcanic deposit regions that were in proximity to the epicentres. More than 500 lives were lost and thousands of buildings were perished during the earthquake events (Nugroho, 2018).

Sentinel-1 data is used in the tutorial to study ground displacements due to these earthquakes. Such measurements of ground displacement and uplift can give insights on the relative motion of faults in the region and can be useful for creating a robust disaster management plan for the affected area.

### Data and Methods

The Sentinel-1 SLC dataset contains the Synthetic Aperture Radar (SAR) data obtained by the sensor Sentinel-1 operating in the microwave C-Band wavelength. The SAR sensors are installed on a two-satellite (Sentinel-1A and Sentinel-1B) constellation orbiting the Earth. The S1 SLC data are a Level-1 data product, which is obtained from Level-0 raw data after a series of processing steps including internal calibration, Doppler centroid estimation, single look complex focusing (range and azimuth processing) and some post-processing. The Level-1 SLC product consist of geo-referenced focused SAR data in slant-range geometry. The Level-1 SLC product also preserves the radar amplitude and phase information in all-weather, day or night conditions. For more information, on SLC product please refer Sentinel web-page of European Space Agency (ESA) (https://sentinel.esa.int/web/sentinel/missions/sentinel-1/data-products) . 

In this tutorial, SLC data are used for studying ground displacements for the Lombok earthquake series. Table 1 summarizes the S1 SLC data used in the study. The S1 satellite during its ascending pass has path 156 and frame 1149 over the Lombok region. Similarly, for the descending pass, path and frame are 32 and 619 respectively. For each ascending and descending pass, six SLCs are obtained. SLCs pairs are created to generate an interferogram for that pair that gives an estimate of ground displacements and uplift due to earthquakes. For example, the interferogram generated from the SLC pair of 27 July and 2 August will determine the ground displacement that occurred between these two dates. Similarly, interferograms for each SLC pair are created as shown in Figure 2. 



---
###### _The content of the tutorial is produced by postdoc scholars and faculty members at the Earth Observatory of Singapore (Nanyang Technological University, Singapore). For permission to reproduce or use the content here for your work, please [contact our researchers](https://earthobservatory.sg/research-group/geodesy-group-emma-hill/people)._
---

**Curators:** _[Alok Bhardwaj](https://earthobservatory.sg/people/alok-bhardwaj), [Shi Tong Chin](https://earthobservatory.sg/people/chin-shi-tong)_

### Introduction

The Sentinel-1 SLC (S1 SLC) dataset contains the Synthetic Aperture Radar (SAR) data obtained by the sensor Sentinel-1 operating in the microwave C-Band wavelength. The SAR sensors are installed on a two-satellite (Sentinel-1A and Sentinel-1B) constellation orbiting the Earth. The S1 SLC data are a Level-1 data product, which is obtained from Level-0 raw data after a series of processing steps including internal calibration, Doppler centroid estimation and single look complex focusing (range and azimuth processing). The Level-1 SLC product consists of geo-referenced focused SAR data in slant-range geometry. The Level-1 SLC product also preserves the radar amplitude and phase information in all-weather, day or night conditions. For more information on the SLC product please refer Sentinel web-page of European Space Agency (ESA) (https://sentinel.esa.int/web/sentinel/missions/sentinel-1/data-products). 

A SLC contains SAR amplitude and phase information. Amplitude refers to the strength of the signal backscattered from the ground, whereas phase carries distance information between the satellite and the ground. For a co-registered SLC pair, the difference in the phase information can be exploited to measure the changes in the topography that occurred between the acquisition of the SLCs in the pair. This phase difference, or interferometric phase, forms the interferogram, usually presented in the form of 2-pi cycles (or fringes). A series of steps are required to generate an interferogram from a SLC pair including co-registration of SLCs in the pair, speckle noise removal, and topography removal. For absolute values of ground displacements, phase unwrapping and phase to displacement conversion are applied. In this tutorial, we are demonstrating how to generate interferograms from a given SLC pair.

Processing of SLCs can be done via GMTSAR which is an open source interferometric SAR (InSAR) processing software based on Generic Mapping Tools (GMT). The following is a list of online resources to learn more about GMTSAR:
 * [GMTSAR website](https://topex.ucsd.edu/gmtsar/)
 * [Installation instructions for GMTSAR](http://gmt.soest.hawaii.edu/projects/gmt5sar/wiki). 
 * [GMTSAR software course materials on UNAVCO website](https://www.unavco.org/education/professional-development/short-courses/course-materials/insar/insar.html)
 * [InSAR time series generation tutorial](https://topex.ucsd.edu/gmtsar/tar/sentinel_time_series.pdf) (by Scripps Institution of Oceanography)



---

###### _At present, the GMTSAR code is not included in the tutorial. We will soon update the tutorial with properly annotated code and SLC pairs for the users to produce interferograms with GMTSAR._

---

### Methods and Data
(WIP)

### Results and Discussion
(WIP)



---
###### _The content of the tutorial is produced by postdoc scholars and faculty members at EOS. For permission to use the content of the material for your work, please [contact our researchers](https://earthobservatory.sg/research-group/geodesy-group-emma-hill/people)._
---

**Curators:** _[Alok Bhardwaj](https://earthobservatory.sg/people/alok-bhardwaj), [Shi Tong Chin](https://earthobservatory.sg/people/chin-shi-tong), [Nina Lin](http://www.earth.sinica.edu.tw/~ninalin/ninalin.htm)_

### Introduction

The Sentinel-1 SLC (S1 SLC) dataset contains the Synthetic Aperture Radar (SAR) data obtained by the sensor Sentinel-1 operating in the microwave C-Band wavelength. The SAR sensors are installed on a two-satellite (Sentinel-1A and Sentinel-1B) constellation orbiting the Earth. The S1 SLC data are a Level-1 data product, which is obtained from Level-0 raw data after a series of processing steps including internal calibration, Doppler centroid estimation and single look complex focusing (range and azimuth processing). The Level-1 SLC product consists of geo-referenced focused SAR data in slant-range geometry. The Level-1 SLC product also preserves the radar amplitude and phase information in all-weather, day or night conditions. For more information on the SLC product please refer to the Sentinel web-page on European Space Agency (ESA) (https://sentinel.esa.int/web/sentinel/missions/sentinel-1/data-products). 

A SLC contains SAR amplitude and phase information. Amplitude refers to the strength of the signal backscattered from the ground, whereas phase carries distance information between the satellite and the ground. For a co-registered SLC pair, the difference in the phase information can be exploited to measure the changes in the topography that occurred between the acquisition of the SLCs in the pair. This phase difference, or interferometric phase, forms the interferogram, usually presented in the form of 2-pi cycles (or fringes). The main steps for generating an interferogram includes co-registration of SLCs and topography removal. For obtaining the continuous ground displacement field, phase unwrapping and phase to displacement conversion are applied. In this tutorial, we are demonstrating how to generate an interferogram from a given SLC pair.
Processing of SLCs can be done via GMTSAR which is an open source interferometric SAR (InSAR) processing software based on Generic Mapping Tools (GMT). The following is a list of online resources to learn more about GMTSAR:
 * [GMTSAR website](https://topex.ucsd.edu/gmtsar/)
     * [GMTSAR handbook](https://topex.ucsd.edu/gmtsar/tar/GMTSAR_2ND_TEX.pdf)
     * [InSAR time series generation tutorial](https://topex.ucsd.edu/gmtsar/tar/sentinel_time_series.pdf) 
 * [Installation instructions for GMTSAR](http://gmt.soest.hawaii.edu/projects/gmt5sar/wiki). 
 * [QingKai's blog on GMTSAR processing](https://qingkaikong.blogspot.com/2016/08/sentinel-1a-data-processing.html)
 * [More GMTSAR software course materials on UNAVCO website](https://www.unavco.org/education/professional-development/short-courses/course-materials/insar/insar.html)




---

###### _At present, the GMTSAR code is not included in the tutorial. We will soon update the tutorial with properly annotated code and SLC pairs for the users to produce interferograms with GMTSAR._

---

### Case Studies

**Data Access**

|Event/Area|Pass      |Path         |Dates considered for <br> generating interferogram |SLC Download <br>(from opendataset bucket)  | POEORB <br>(from ESA)|
|----------|----------|----------|----------------------------------------------|------------------|-------------|
|[Kumamoto Earthquake](https://github.com/earthobservatory/sentinel1-opds/wiki/Kumamoto-Earthquake-Demo)|  Ascending | 156 | 8th April 2016 <br> 20th April 2016 | [20160408_TN156](http://sentinel1-slc-seasia-pds.s3-website-ap-southeast-1.amazonaws.com/datasets/slc/v1.1/2016/04/08/S1A_IW_SLC__1SSV_20160408T091355_20160408T091430_010728_01001F_83EB/S1A_IW_SLC__1SSV_20160408T091355_20160408T091430_010728_01001F_83EB.zip) <br> [20160420_TN156](http://sentinel1-slc-seasia-pds.s3-website-ap-southeast-1.amazonaws.com/datasets/slc/v1.1/2016/04/20/S1A_IW_SLC__1SSV_20160420T091355_20160420T091423_010903_010569_F9CE/S1A_IW_SLC__1SSV_20160420T091355_20160420T091423_010903_010569_F9CE.zip)| [20160408](http://aux.sentinel1.eo.esa.int/POEORB/2016/04/28/S1A_OPER_AUX_POEORB_OPOD_20160428T121507_V20160407T225943_20160409T005943.EOF) <br> [20160420](http://aux.sentinel1.eo.esa.int/POEORB/2016/05/10/S1A_OPER_AUX_POEORB_OPOD_20160510T121510_V20160419T225943_20160421T005943.EOF)|



Kumamoto Earthquake Interferogram 
<p align="center">
<img src="https://github.com/earthobservatory/sentinel1-opds/blob/master/misc/kumamoto/kumamoto.png" width="750">
</p>

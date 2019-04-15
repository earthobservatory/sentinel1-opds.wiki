**Curators:** _[Alok Bhardwaj](https://earthobservatory.sg/people/alok-bhardwaj), [Shi Tong Chin](https://earthobservatory.sg/people/chin-shi-tong)_


## Table of Contents

1. [Introduction](#introduction)
2. [Data and Methods](#data-and-methods)
3. [Results and Discussion](#results-and-discussion)(WIP)
4. [Conclusion](#conclusion) (WIP)
5. [Acknowledgments](#acknowledgments)

## Introduction

This tutorial showcases the application of Sentinel 1 Single Look Complex (SLC) data for studying ground movement during the 2016 Kumamoto earthquake, when a shallow earthquake series of magnitude 6.5 to 7.0 occurred in the Kyushu Region, southern Japan on April 2016. 

The earthquake series started with a foreshock of Mw 6.2 on 14th April, followed by a second stronger earthquake of Mw 7.0. 

Sentinel-1 data is used in the tutorial to study ground displacements due to these earthquakes. Such measurements of ground displacement and uplift can give insights on the relative motion of faults in the region and can be useful for creating a robust disaster management plan for the affected area. 

## Data and Methods

Here, we are going to demonstrate how to create interferograms to analyse ground deformation with [GMTSAR] from the Kumamoto earthquake event from Sentinel-1 co-seismic SLC Pair available through the AWS Public Dataset Program.

##### Table 1: Satellite pass, path, frame number and download links of SLCs for the Lombok 2018 earthquakes. SLC pairs are created to generate interferograms to study ground displacement

|Pass      |Path         |Dates considered for <br> generating interferogram |SLC Download <br>(from opendataset bucket)  | POEORB <br>(from ESA)|
|----------|----------|----------------------------------------------|------------------|-------------|
|Ascending | 156 | 8th April 2016 <br> 20th April 2016 | [20160408_TN156](http://sentinel1-slc-seasia-pds.s3-website-ap-southeast-1.amazonaws.com/datasets/slc/v1.1/2016/04/08/S1A_IW_SLC__1SSV_20160408T091355_20160408T091430_010728_01001F_83EB/S1A_IW_SLC__1SSV_20160408T091355_20160408T091430_010728_01001F_83EB.zip) <br> [20160420_TN156](http://sentinel1-slc-seasia-pds.s3-website-ap-southeast-1.amazonaws.com/datasets/slc/v1.1/2016/04/20/S1A_IW_SLC__1SSV_20160420T091355_20160420T091423_010903_010569_F9CE/S1A_IW_SLC__1SSV_20160420T091355_20160420T091423_010903_010569_F9CE.zip)| [20160408](http://aux.sentinel1.eo.esa.int/POEORB/2016/04/28/S1A_OPER_AUX_POEORB_OPOD_20160428T121507_V20160407T225943_20160409T005943.EOF) <br> [20160420](http://aux.sentinel1.eo.esa.int/POEORB/2016/05/10/S1A_OPER_AUX_POEORB_OPOD_20160510T121510_V20160419T225943_20160421T005943.EOF)|

### 1. Ensure you have GMTSAR installed.
Installation instructions for GMTSAR can be found [here](http://gmt.soest.hawaii.edu/projects/gmt5sar/wiki).

### 2. Download essential datasets
1. **Sentinel-1 SLC Pair** <br>
    Download the SLC Pair from the AWS Open Data bucket ([Table 1](), SLC Download). <br> Alternatively, you may read more about accessing Sentinel-1 SLCs for Asia, South and Southeast Asia [here]. Unzip the SLCs, you will see your SLC product is in a [SAFE format](https://sentinel.esa.int/web/sentinel/user-guides/sentinel-1-sar/data-formats/safe-specification).

1. **Precise Orbital Data (POEORB)** <br>
Download Sentinel-1's Precise Orbital Data from ESA ([Table 1](), POEORB).<br> Alternatively, you may search and obtain the POEORB independently for the period of interest (refer to Table 1) [here](https://qc.sentinel1.eo.esa.int/aux_poeorb/). 
    
1. **SRTM Digital Elevation Model**<br> The DEM (`dem.grd`) file for the region of interest of our SLCs has to be acquired to geocode the final output. You may obtain the DEM from https://topex.ucsd.edu/gmtsar/demgen/ with the following inputs:
    * N: 34.816818
    * S: 32.290516
    * E: 133.095947
    * W: 129.962555

---

###### _At present, the GMTSAR code is not included in the tutorial. We will soon update the tutorial with properly annotated code for the users to reproduce the results._
---


### 3. Batch processing scripts and config
### 4. Create directory structure for GMTSAR processing
### 5. Run Alignment
### 6. Process Sentinel-1A TOPS data to interferogram.

### 7. Inspecting the Interferograms
The interferograms are all in the `intf` folders of respective subswath (`F1/F2/F3`) folders:

The wrapped interferogram `./F1/intf/2016098_2016110/intf/phasefilt_mask_ll.kml`:
<p align="center">
<img src="https://github.com/earthobservatory/sentinel1-opds/blob/master/misc/kumamoto/kumamoto.png" width="750">
</p>

The unwrapped interferogram `./F1/intf/2016098_2016110/intf/unwrap_mask_ll.kml` :
<p align="center">
<img src="https://github.com/earthobservatory/sentinel1-opds/blob/master/misc/kumamoto/kumamoto-unwrap.png" width="750">
</p>

## Results and Discussion 
(WIP)

The colored contours in the wrapped interferogram represent interference fringes between the two SLCs. A color cycle in the interferogram represents an elevation change of half of the sensor’s wavelength. If the fringes appear to be stacked together or closer to each other then it represents greater ground displacement in that region where the epicenter of the earthquake might be located. 


## Conclusion 
(WIP)

## Acknowledgements

1. [QingKai's blog on GMTSAR](https://qingkaikong.blogspot.com/2016/08/sentinel-1a-data-processing.html)


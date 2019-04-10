
---
###### _The content of the tutorial is produced by Rino Salman, PhD student at the Earth Observatory of Singapore (Nanyang Technological University, Singapore) in collaboration with postdoc scholars and faculty members at EOS (see [Acknowledgments](#acknowledgments)). For permission to reproduce or use the content here for your work, please [contact our researchers](https://earthobservatory.sg/research-group/geodesy-group-emma-hill/people)._
---

### Table of Contents

1. [Introduction](#introduction)
2. [Data and Methods](#data-and-methods)
3. [Results and Discussion](#results-and-discussion)
4. [Conclusion](#conclusion)
5. [Acknowledgments](#acknowledgments)

### Introduction

This tutorial showcases the application of Sentinel 1 Single Look Complex (SLC) data for studying ground movement during the 2018 Lombok earthquake, when a shallow earthquake series of magnitude 4.0 to 6.9 occurred in the northern region of Lombok, eastern Indonesia from July to December 2018 (Figure 1). 

The earthquake series started with a Mw 6.4 on 28 July, followed by 18 M >4 events in the following one week. Eight days later, a second stronger earthquake of Mw 6.9 occurred ~30 km to the west of Lombok, followed by 51 M >4 events in the following two weeks, with the largest one of Mw 5.9 that occurred on 9 August. Following these numerous events, two earthquakes of Mw 6.3 and 6.9 with a time lag of ~10 hours occurred ~60 km to the east on 19 August. The prior two earthquakes were followed by more than 50 M >4 events until 26 December 2018. 

The epicenter locations of the M >6 events, based on the U.S. Geological Survey (USGS) National Earthquake Information Center catalog, are located at areas that are mostly made of volcanic rocks: lahar, tuffs, and other volcanic deposits of active Mount Rinjani (Manga et al., 1994; Ganas et al., 2018). Many local residences are built on these volcanic deposit regions that were in proximity to the epicentres. More than 500 lives were lost and thousands of buildings were perished during the earthquake events (Nugroho, 2018).

Sentinel-1 data is used in the tutorial to study ground displacements due to these earthquakes. Such measurements of ground displacement and uplift can give insights on the relative motion of faults in the region and can be useful for creating a robust disaster management plan for the affected area.

### Data and Methods

The Sentinel-1 SLC dataset contains the Synthetic Aperture Radar (SAR) data obtained by the sensor Sentinel-1 operating in the microwave C-Band wavelength. The SAR sensors are installed on a two-satellite (Sentinel-1A and Sentinel-1B) constellation orbiting the Earth. The S1 SLC data are a Level-1 data product, which is obtained from Level-0 raw data after a series of processing steps including internal calibration, Doppler centroid estimation, single look complex focusing (range and azimuth processing) and some post-processing. The Level-1 SLC product consists of geo-referenced focused SAR data in slant-range geometry. The Level-1 SLC product also preserves the radar amplitude and phase information in all-weather, day or night conditions. For more information, on SLC product please refer Sentinel web-page of European Space Agency (ESA) (https://sentinel.esa.int/web/sentinel/missions/sentinel-1/data-products). 

In this tutorial, SLC data are used for studying ground displacements for the Lombok earthquake series. [Table 1](#table-1-satellite-pass-path-and-frame-number-of-slcs-for-the-lombok-2018-earthquakes-slc-pairs-are-created-to-generate-interferograms-to-study-ground-displacement) summarizes the S1 SLC data used in the study. The S1 satellite during its ascending pass has path 156 and frame 1149 over the Lombok region. Similarly, for the descending pass, path and frame are 32 and 619 respectively. For each ascending and descending pass, six SLCs are obtained. SLCs pairs are created to generate an interferogram for that pair that gives an estimate of ground displacements and uplift due to earthquakes. For example, the interferogram generated from the SLC pair of 27 July and 2 August will determine the ground displacement that occurred between these two dates. Similarly, interferograms for each SLC pair are created as shown in [Figure 2](#figure-2-interferograms-for-each-slc-pair-for-ascending-top-row-and-descending-bottom-row-pass-date-pairs-are-chosen-based-on-availability-of-slc-data-as-well-as-occurrence-of-earthquakes). 

<p align="center">
<img src="https://github.com/earthobservatory/sentinel1-opds/blob/master/misc/lombokeq_location.png" width="750">
</p>

##### Figure 1: Location of Lombok, where a series of earthquakes occurred between July and August 2018. Earthquakes occurred in the Northern Region of Lombok with M6.4 on 28 July, M6.9 on 5 August, M6.3 and M6.9 on 19 August. 

##### Table 1: Satellite pass, path, and frame number of SLCs for the Lombok 2018 earthquakes. SLC pairs are created to generate interferograms to study ground displacement


|Pass      |Path      |Frame    |Dates considered for <br> generating interferogram |SLC Download <br>(from opendataset bucket)  | POEORB <br>(from ESA)|
|----------|----------|---------|----------------------------------------------|------------------|-------------|
|Ascending |156       |1149     |27 July and 2 August                          |[20180727-TN156](http://sentinel1-slc-seasia-pds.s3-website-ap-southeast-1.amazonaws.com/datasets/slc/v1.1/2018/07/27/S1A_IW_SLC__1SDV_20180727T104117_20180727T104147_022978_027E6E_612F/S1A_IW_SLC__1SDV_20180727T104117_20180727T104147_022978_027E6E_612F.zip)<br>[20180802-TN156](http://sentinel1-slc-seasia-pds.s3-website-ap-southeast-1.amazonaws.com/datasets/slc/v1.1/2018/08/02/S1B_IW_SLC__1SDV_20180802T104033_20180802T104103_012082_0163FA_1B9E/S1B_IW_SLC__1SDV_20180802T104033_20180802T104103_012082_0163FA_1B9E.zip)| [20180727](http://aux.sentinel1.eo.esa.int/POEORB/2018/08/16/S1A_OPER_AUX_POEORB_OPOD_20180816T120712_V20180726T225942_20180728T005942.EOF)<br> [20180802](http://aux.sentinel1.eo.esa.int/POEORB/2018/08/22/S1B_OPER_AUX_POEORB_OPOD_20180822T110644_V20180801T225942_20180803T005942.EOF)|
|Ascending |156       |1149     |2 and 8 August                                |[20180808-TN156](http://sentinel1-slc-seasia-pds.s3-website-ap-southeast-1.amazonaws.com/datasets/slc/v1.1/2018/08/08/S1A_IW_SLC__1SDV_20180808T104118_20180808T104148_023153_0283E8_9A37/S1A_IW_SLC__1SDV_20180808T104118_20180808T104148_023153_0283E8_9A37.zip) | [20180808](http://aux.sentinel1.eo.esa.int/POEORB/2018/08/28/S1A_OPER_AUX_POEORB_OPOD_20180828T120734_V20180807T225942_20180809T005942.EOF)|
|Ascending |156       |1149     |14 and 20 August                              |[20180814-TN156](http://sentinel1-slc-seasia-pds.s3-website-ap-southeast-1.amazonaws.com/datasets/slc/v1.1/2018/08/14/S1B_IW_SLC__1SDV_20180814T104034_20180814T104103_012257_016962_13F8/S1B_IW_SLC__1SDV_20180814T104034_20180814T104103_012257_016962_13F8.zip) <br>[20180820-TN156](http://sentinel1-slc-seasia-pds.s3-website-ap-southeast-1.amazonaws.com/datasets/slc/v1.1/2018/08/20/S1A_IW_SLC__1SDV_20180820T104118_20180820T104148_023328_028992_2A82/S1A_IW_SLC__1SDV_20180820T104118_20180820T104148_023328_028992_2A82.zip)|[20180814](http://aux.sentinel1.eo.esa.int/POEORB/2018/09/03/S1B_OPER_AUX_POEORB_OPOD_20180903T110533_V20180813T225942_20180815T005942.EOF) <br>[20180820](http://aux.sentinel1.eo.esa.int/POEORB/2018/09/09/S1A_OPER_AUX_POEORB_OPOD_20180909T120807_V20180819T225942_20180821T005942.EOF)|
|Descending|32        |619      |18 and 30 July                                | [20180718-TN32](http://sentinel1-slc-seasia-pds.s3-website-ap-southeast-1.amazonaws.com/datasets/slc/v1.1/2018/07/18/S1A_IW_SLC__1SDV_20180718T215300_20180718T215329_022854_027A6F_95E5/S1A_IW_SLC__1SDV_20180718T215300_20180718T215329_022854_027A6F_95E5.zip) <br> [20180730-TN32](http://sentinel1-slc-seasia-pds.s3-website-ap-southeast-1.amazonaws.com/datasets/slc/v1.1/2018/07/30/S1A_IW_SLC__1SDV_20180730T215301_20180730T215330_023029_027FF4_17F1/S1A_IW_SLC__1SDV_20180730T215301_20180730T215330_023029_027FF4_17F1.zip)| [20180718](http://aux.sentinel1.eo.esa.int/POEORB/2018/08/07/S1A_OPER_AUX_POEORB_OPOD_20180807T120751_V20180717T225942_20180719T005942.EOF)<br> [20180730](http://aux.sentinel1.eo.esa.int/POEORB/2018/08/19/S1A_OPER_AUX_POEORB_OPOD_20180819T120721_V20180729T225942_20180731T005942.EOF)|
|Descending|32        |619      |30 July and 5 August                          |[20180805-TN32](http://sentinel1-slc-seasia-pds.s3-website-ap-southeast-1.amazonaws.com/datasets/slc/v1.1/2018/08/05/S1B_IW_SLC__1SDV_20180805T215224_20180805T215259_012133_01657B_089F/S1B_IW_SLC__1SDV_20180805T215224_20180805T215259_012133_01657B_089F.zip)|[20180805](http://aux.sentinel1.eo.esa.int/POEORB/2018/08/25/S1B_OPER_AUX_POEORB_OPOD_20180825T110641_V20180804T225942_20180806T005942.EOF)|
|Descending|32        |619      |17 and 23 August                              |[20180817-TN32](http://sentinel1-slc-seasia-pds.s3-website-ap-southeast-1.amazonaws.com/datasets/slc/v1.1/2018/08/17/S1B_IW_SLC__1SDV_20180817T215225_20180817T215300_012308_016AE7_CA51/S1B_IW_SLC__1SDV_20180817T215225_20180817T215300_012308_016AE7_CA51.zip) <br> [20180823-TN32](http://sentinel1-slc-seasia-pds.s3-website-ap-southeast-1.amazonaws.com/datasets/slc/v1.1/2018/08/23/S1A_IW_SLC__1SDV_20180823T215302_20180823T215331_023379_028B27_A36E/S1A_IW_SLC__1SDV_20180823T215302_20180823T215331_023379_028B27_A36E.zip)| [20180817](http://aux.sentinel1.eo.esa.int/POEORB/2018/09/06/S1B_OPER_AUX_POEORB_OPOD_20180906T110813_V20180816T225942_20180818T005942.EOF) <br> [20180823](http://aux.sentinel1.eo.esa.int/POEORB/2018/09/12/S1A_OPER_AUX_POEORB_OPOD_20180912T120728_V20180822T225942_20180824T005942.EOF)|


A SLC contains SAR signal amplitude and phase information. Amplitude refers to the strength of the signal response from the ground, whereas phase measures the distance between satellite and ground as a fraction of the SAR signal. For a co-registered SLC pair, the difference in the phase information can be exploited to measure the changes in the topography on the ground that occurred between the acquisition of the SLCs in the pair. A series of steps are required to generate an interferogram from a SLC pair including co-registration of SLCs in the pair, speckle noise removal, and topography removal. For absolute values of ground displacements, phase unwrapping and phase to displacement conversion are applied. In this tutorial, we are demonstrating how to generate interferograms from a given SLC pair.

The processing is done in GMTSAR which is an open source interferometric SAR (InSAR) processing software based on Generic Mapping Tools (GMT). The following is a list of online resources to learn more about GMTSAR:
 * [GMTSAR website](https://topex.ucsd.edu/gmtsar/)
 * [Installation instructions for GMTSAR](http://gmt.soest.hawaii.edu/projects/gmt5sar/wiki). 
 * [GMTSAR software course materials on UNAVCO website](https://www.unavco.org/education/professional-development/short-courses/course-materials/insar/insar.html)

---

###### _At present, the GMTSAR code is not included in the tutorial. We will soon update the tutorial with properly annotated code for the users to reproduce the results._

---


### Results and Discussion

[Figure 2](#figure-2-interferograms-for-each-slc-pair-for-ascending-top-row-and-descending-bottom-row-pass-date-pairs-are-chosen-based-on-availability-of-slc-data-as-well-as-occurrence-of-earthquakes) shows the interferograms for ascending pass in the top row and descending pass in the bottom row. An interferogram represents the phase difference between two SLCs in the pair. For example, the interferogram for M6.4 earthquake on 28 July shows phase difference between SLCs on 27 July and 2 August. The colored contours in the interferogram represent interference fringes between the two SLCs. A color cycle in the interferogram represents an elevation change of half of the sensor’s wavelength. If the fringes appear to be stacked together or closer to each other then it represents greater ground displacement in that region where the epicenter of the earthquake might be located. For the earthquake on 28 July, fringes are stacked together in the north of Lombok representing that the epicenter of the earthquake should be located in that region. USGS confirmed that the epicenter for the earthquake was located in the north of Lombok on 28 July. 

Similar interpretations can be made for other interferograms in the ascending and descending pass. Interestingly, for two earthquakes of M 6.3 and M 6.9 on 19 August, fringes are stacked together more closely in the North and North-East part of Lombok representing ground displacement in both the passes. In the North, the color of fringes changes from blue to red in ascending pass denoting movement away from the satellite, whereas for the descending pass color changes from blue to yellow denoting movement towards the satellite. For the North-East part, the movement of the ground is away from the satellite in both the passes. Collectively, the North of Lombok may have experienced uplift while North-East part may have subsided due to the earthquake on 19 August.  

<p align="center">
<img src="https://github.com/earthobservatory/sentinel1-opds/blob/master/misc/lombok_ifg.png" width="800">
</p>

##### Figure 2: Interferograms for each SLC pair for ascending (top row) and descending (bottom row) pass. Date pairs are chosen based on availability of SLC data as well as occurrence of earthquakes. 


### Conclusion
Lombok Region in eastern Indonesia was battered by a series of earthquakes between July and August in 2018. Sentinel-1 SLC data are used to study the displacements and uplift caused due to these earthquakes. Results indicate that S1 SLC data succeeded in determining the displacements by creating interferograms and exploiting the phase information that is embedded in the SLCs. The tutorial showcases the usefulness of Sentinel-1 data in studying natural hazards. As Asia and SE Asia is prone to a range of natural hazards, Sentinel-1 can prove to be an indispensable tool to study and monitor such hazards.

### Acknowledgements

**Authors:
<u>[Rino Salman](https://www.earthobservatory.sg/people/rino-salman)</u>**, _[Eric O. Lindsey](https://www.planetmechanic.net/)_, _[Shengji Wei](https://www.earthobservatory.sg/people/wei-shengji)_, _[Emma Hill](https://emmahill.squarespace.com/)_

**Curators:** _[Alok Bhardwaj](https://earthobservatory.sg/people/alok-bhardwaj), [Shi Tong Chin](https://earthobservatory.sg/people/chin-shi-tong)_

**References**:

1. Ganas, A, Kourkouli, P, Briole, P, Moshou, A, Elias, P, Parcharidis, I, 2018. Coseismic Displacements from Moderate-Size Earthquakes Mapped by Sentinel-1 Differential Interferometry: The Case of February 2017 Gulpinar Earthquake Sequence (Biga Peninsula, Turkey). Remote Sens., 10, 1089, http://www.mdpi.com/2072-4292/10/7/1089 

1. Manga, S.A. et al. (1994). Geological map of the Lombok sheet, West Nusatenggara. Scale 1:2500000

1. Nugroho, S. P. (2018, October 1). Jangan lupa ribuan korban gempa Lombok sumbawa juga masih memerlukan bantuan kita. Retrieved from https://www.bnpb.go.id


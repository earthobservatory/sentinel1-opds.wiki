**Curators:** _[Shi Tong Chin](https://earthobservatory.sg/people/chin-shi-tong), [Alok Bhardwaj](https://earthobservatory.sg/people/alok-bhardwaj) _


## Table of Contents

1. [Introduction](#introduction)
2. [Data and Methods](#data-and-methods)
3. [Results and Discussion](#results-and-discussion)(WIP)
4. [Conclusion](#conclusion) (WIP)
5. [Acknowledgements](#acknowledgements)

## Introduction

This tutorial showcases the application of Sentinel 1 Single Look Complex (SLC) data for studying ground movement during the 2016 Kumamoto earthquake, when a shallow earthquake series of magnitude 6.5 to 7.0 occurred in the Kyushu Region, southern Japan on April 2016. 

The earthquake series started with a foreshock of Mw 6.2 on 14th April, followed by a second stronger earthquake of Mw 7.0 the next day. 

Sentinel-1 data is used in the tutorial to study ground displacements due to these earthquakes. Such measurements of ground displacement and uplift can give insights on the relative motion of faults in the region and can be useful for creating a robust disaster management plan for the affected area. 

## Data and Methods

Here, we are going to demonstrate how to create interferograms to analyse ground deformation with [GMTSAR] from the Kumamoto earthquake event from Sentinel-1 co-seismic SLC Pair available through the AWS Public Dataset Program.

##### Table 1: Satellite pass, path, frame number and download links of SLCs for the Lombok 2018 earthquakes. SLC pairs are created to generate interferograms to study ground displacement

|Pass      |Path         |Dates considered for <br> generating interferogram |SLC Download <br>(from opendataset bucket)  | POEORB <br>(from ESA)|
|----------|----------|----------------------------------------------|------------------|-------------|
|Ascending | 156 | 8th April 2016 <br> 20th April 2016 | [20160408_TN156](http://sentinel1-slc-seasia-pds.s3-website-ap-southeast-1.amazonaws.com/datasets/slc/v1.1/2016/04/08/S1A_IW_SLC__1SSV_20160408T091355_20160408T091430_010728_01001F_83EB/S1A_IW_SLC__1SSV_20160408T091355_20160408T091430_010728_01001F_83EB.zip) <br> [20160420_TN156](http://sentinel1-slc-seasia-pds.s3-website-ap-southeast-1.amazonaws.com/datasets/slc/v1.1/2016/04/20/S1A_IW_SLC__1SSV_20160420T091355_20160420T091423_010903_010569_F9CE/S1A_IW_SLC__1SSV_20160420T091355_20160420T091423_010903_010569_F9CE.zip)| [20160408](http://aux.sentinel1.eo.esa.int/POEORB/2016/04/28/S1A_OPER_AUX_POEORB_OPOD_20160428T121507_V20160407T225943_20160409T005943.EOF) <br> [20160420](http://aux.sentinel1.eo.esa.int/POEORB/2016/05/10/S1A_OPER_AUX_POEORB_OPOD_20160510T121510_V20160419T225943_20160421T005943.EOF)|

---

###### ~~_At present, the GMTSAR code is not included in the tutorial. We will soon update the tutorial with properly annotated code for the users to reproduce the results._~~
---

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
       
### 3. Batch processing scripts and config
After downloading the SLCs, POEORB and DEM, download or copy the following scripts:
1. [`s1a.config.txt`](https://github.com/earthobservatory/sentinel1-opds/blob/master/misc/kumamoto/config.s1a.txt) <br>
    - Configuration file to define settings for running the InSAR processing module (`p2p_S1_TOPS.csh`). <br>
    - The attached file is used for this example. You may consider changing the configuration to suit your needs, as commented in the config file.
    
1. [`run_preproc_align.sh`](https://github.com/earthobservatory/sentinel1-opds/blob/master/misc/kumamoto/run_preproc_align.sh) <br>
    - Script to run preprocessing and alignment of the SAR images with `align_tops_esd.csh`
        
1. [`run_tops.sh`](https://github.com/earthobservatory/sentinel1-opds/blob/master/misc/kumamoto/run_tops.sh)<br>
    - Main script to run processing to create interferograms with `p2p_S1_TOPS.csh`

### 4. Create directory structure for GMTSAR processing
Create a new directory (in this example: `gmtsar-test`) which GMTSAR will run and create outputs on and reorganise the downloaded datasets and scripts as such:
 
 ```
    eos-MB:gmtsar-test stchin$ tree -L 3
    .
    ├── config.s1a.txt
    ├── orig
    │   ├── S1A_IW_SLC__1SSV_20160408T091355_20160408T091430_010728_01001F_83EB.SAFE
    │   │   ├── <all the SAFE files here>
    │   ├── S1A_IW_SLC__1SSV_20160420T091355_20160420T091423_010903_010569_F9CE.SAFE
    │   │   ├── <all the SAFE files here>
    │   ├── S1A_OPER_AUX_POEORB_OPOD_20160428T121507_V20160407T225943_20160409T005943.EOF
    │   └── S1A_OPER_AUX_POEORB_OPOD_20160510T121510_V20160419T225943_20160421T005943.EOF
    ├── run_preproc_align.sh
    ├── run_tops.sh
    └── topo
        └── dem.grd
```
   
### 5. Run Alignment
In your directory, run `run_preproc_align.sh`, specifying the SLCs Pair and corresponding POEORB files as such:

```
    ./run_preproc_align.sh S1A_IW_SLC__1SSV_20160408T091355_20160408T091430_010728_01001F_83EB.SAFE S1A_IW_SLC__1SSV_20160420T091355_20160420T091423_010903_010569_F9CE.SAFE S1A_OPER_AUX_POEORB_OPOD_20160428T121507_V20160407T225943_20160409T005943.EOF S1A_OPER_AUX_POEORB_OPOD_20160510T121510_V20160419T225943_20160421T005943.EOF
```

After the run is complete, you should get new folders, `F1`, `F2`, `F3` and `raw`:

```
    eos-MB:gmtsar-test stchin$ tree -L 3
    .
    ├── F1
    │   ├── config.s1a.txt -> ../config.s1a.txt
    │   ├── raw
    │   │   ├── <many *.LED, *.BB *.PRM, *.SLC files symlinked to ../../raw>
    │   └── topo
    │       └── dem.grd -> ../../topo/dem.grd
    ├── F2
    │   ├── config.s1a.txt -> ../config.s1a.txt
    │   ├── raw
    │   │   ├── <many *.LED, *.BB *.PRM, *.SLC files symlinked to ../../raw>
    │   └── topo
    │       └── dem.grd -> ../../topo/dem.grd
    ├── F3
    │   ├── config.s1a.txt -> ../config.s1a.txt
    │   ├── raw
    │   │   ├── <many *.LED, *.BB *.PRM, *.SLC files symlinked to ../../raw>
    │   └── topo
    │       └── dem.grd -> ../../topo/dem.grd
    ├── config.s1a.txt
    ├── orig
    │   ├── S1A_IW_SLC__1SSV_20160408T091355_20160408T091430_010728_01001F_83EB.SAFE
    │   │   ├── <all the SAFE files here>
    │   ├── S1A_IW_SLC__1SSV_20160420T091355_20160420T091423_010903_010569_F9CE.SAFE
    │   │   ├── <all the SAFE files here>
    │   ├── S1A_OPER_AUX_POEORB_OPOD_20160428T121507_V20160407T225943_20160409T005943.EOF
    │   └── S1A_OPER_AUX_POEORB_OPOD_20160510T121510_V20160419T225943_20160421T005943.EOF
    ├── raw
    │   ├── S1A_OPER_AUX_POEORB_OPOD_20160428T121507_V20160407T225943_20160409T005943.EOF
    │   ├── S1A_OPER_AUX_POEORB_OPOD_20160510T121510_V20160419T225943_20160421T005943.EOF
    │   ├── <many tiff, xml files symlinked to ../orig/*.SAFE/measurement/>
    │   ├── <many *.LED, *.BB *.PRM, *.SLC files created here>
    │   ├── a.grd
    │   ├── ddphase
    │   ├── dem.grd -> ../topo/dem.grd
    │   ├── gmt.history
    │   ├── offset.dat
    │   ├── r.grd
    ├── run_preproc_align.sh
    ├── run_tops.sh
    └── topo
        └── dem.grd
 ```

### 6. Process Sentinel-1A TOPS data to interferogram.
In your directory, run:
```
./run_tops.sh
```

The `./run_tops.sh` script processes the SLCs with `p2p_S1_TOPS.csh` for all subswaths(`F1`, `F2`, `F3`) sequentially. You may choose to run `p2p_S1_TOPS.csh` in parallel in a computing cluster. After the run is complete, you should get the processed data in each of the `F1/F2/F3` folders. `F1` folder example:

```
    eos-chinshitongMB:F1 stchin$ tree
    .
    ├── SLC
    │   ├── <symlinked LED, SLC files>
    │   ├── <PRM files created>
    ├── config.s1a.txt -> ../config.s1a.txt
    ├── intf
    │   └── 2016098_2016110
    │       ├── <symlinked LED, SLC
    |       ├── <PRM files created>
    │       ├── amp.grd
    │       ├── amp1.grd
    │       ├── amp2.grd
    │       ├── corr.cpt
    │       ├── corr.grd
    │       ├── corr.pdf
    │       ├── corr_ll.grd
    │       ├── corr_ll.kml
    │       ├── corr_ll.png
    │       ├── corr_patch.grd
    │       ├── display_amp.cpt
    │       ├── display_amp.grd
    │       ├── display_amp.pdf
    │       ├── display_amp_ll.grd
    │       ├── display_amp_ll.kml
    │       ├── display_amp_ll.png
    │       ├── filtcorr.grd
    │       ├── gauss_100
    │       ├── gmt.conf
    │       ├── gmt.history
    │       ├── ijdec
    │       ├── imagfilt.grd
    │       ├── landmask_ra.grd -> ../../topo/landmask_ra.grd
    │       ├── landmask_ra_patch.grd
    │       ├── los.cpt
    │       ├── los.grd
    │       ├── los.pdf
    │       ├── los_grad.grd
    │       ├── los_ll.grd
    │       ├── los_ll.kml
    │       ├── los_ll.png
    │       ├── mask.grd
    │       ├── mask2.grd
    │       ├── mask2_patch.grd
    │       ├── mask3.grd
    │       ├── phase.cpt
    │       ├── phase.grd
    │       ├── phase.pdf
    │       ├── phase_mask.grd
    │       ├── phase_mask.pdf
    │       ├── phase_mask_ll.grd
    │       ├── phase_mask_ll.kml
    │       ├── phase_mask_ll.png
    │       ├── phase_patch.grd
    │       ├── phasefilt.grd
    │       ├── phasefilt.pdf
    │       ├── phasefilt_ll.grd
    │       ├── phasefilt_mask.grd
    │       ├── phasefilt_mask.pdf
    │       ├── phasefilt_mask_ll.grd
    │       ├── phasefilt_mask_ll.kml
    │       ├── phasefilt_mask_ll.png
    │       ├── raln.grd
    │       ├── ralt.grd
    │       ├── realfilt.grd
    │       ├── snaphu.conf.brief
    │       ├── topo_ra.grd -> ../../topo/topo_ra.grd
    │       ├── trans.dat -> ../../topo/trans.dat
    │       ├── unwrap.cpt
    │       ├── unwrap.grd
    │       ├── unwrap.pdf
    │       ├── unwrap_ll.grd
    │       ├── unwrap_mask.grd
    │       ├── unwrap_mask.pdf
    │       ├── unwrap_mask_ll.grd
    │       ├── unwrap_mask_ll.kml
    │       └── unwrap_mask_ll.png
    ├── raw
    │   └── <many *.LED, *.BB *.PRM, *.SLC files symlinked to ../../raw>
    └── topo
        ├── S1_20160408_091355_F1.LED -> ../raw/S1_20160408_091355_F1.LED
        ├── dem.grd -> ../../topo/dem.grd
        ├── gmt.conf
        ├── gmt.history
        ├── landmask_ra.grd
        ├── master.PRM
        ├── topo_ra.grd
        ├── topo_ra.pdf
        └── trans.dat
  ```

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

We would like to thank the following people and resources which made this tutorial possible:
 * [QingKai's blog on GMTSAR](https://qingkaikong.blogspot.com/2016/08/sentinel-1a-data-processing.html)
 * [Rino Salman](https://www.earthobservatory.sg/people/rino-salman), [Nina Lin](https://earthobservatory.sg/people/nina-lin) for their assistance in providing technical advice.


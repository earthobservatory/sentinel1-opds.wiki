---

Hello! Welcome to the sentinel1-opds wiki! 

Here, we will demonstrate how users can access AWS Opendata Registry's `sentinel1-slc-seasia-pds` bucket and process the data for scientific studies and hazard monitoring.
 
---

S1 Single Look Complex (SLC) data are a Level 1 SAR product. SLC datasets are used to study natural hazards, subsidence, infrastructure monitoring, and many other applications. Our purpose of hosting S1 SLC dataset is to help users to study natural hazards in the defined area of interest. Therefore, we will provide case studies on the application of S1 SLC data in studying floods, earthquakes, and landslides. We believe these case studies will help the users to understand the workflow of the application of S1 SLC data. 

1. **[Accessing the `sentinel1-slc-seasia-pds` bucket](https://github.com/earthobservatory/sentinel1-opds/blob/master/README.md)**
    - Download Script Examples:
        - [sentinel_query_download](https://github.com/ericlindsey/sentinel_query_download) - Batch download from AWS, querying ASF endpoint
        - [aws_get_s1.py](https://github.com/earthobservatory/sentinel1-opds/tree/master/misc/aws_get_s1.py) - Multi-threaded download

1. **[Processing Sentinel 1 SLCs](https://github.com/earthobservatory/sentinel1-opds/wiki/Processing-Sentinel-1-SLCs)**
    - [Kumamoto Earthquake Inteferogram](https://github.com/earthobservatory/sentinel1-opds/wiki/Interferogram-Generation:-Kumamoto-Earthquake)


#### Acknowledgements

We would like to thank Amazon Web Services for providing the storage resources for this program. Also, special thanks to [@pymonger](https://github.com/pymonger) and [@hookhua](https://github.com/hookhua) for their contributions which are vital in making this possible.

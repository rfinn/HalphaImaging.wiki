# Welcome to the Halpha Imaging wiki!

This repository houses the code that we use to reduce Halpha imaging data that was taken with the Mosaic and HDI cameras at the KPNO 0.9-m telescope.

## Code

* Program 1: uat_HDIfixheader.py
  *  This program changes the headers of each .fits file so that we could use the new files as inputs for programs like Scamp & Swarp that required different headers. These new headers included basic WCS information. We also translated non-standard header keywords into more standard names (EX: CMMTOBS --> FILTER).
* Program 2: description
uat_HDIgroupflatfiles.py

## Requirements

The reduction process relies on astropy and iraf.
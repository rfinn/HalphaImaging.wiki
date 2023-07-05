# Mosaic Data

## April 2011 Run

* We have mosaic data covering the Virgo III filament from R. Koopmann.  The data are from 2011, 2012, 2013 and were taken with the Mosaic 1.1 camera. 

* Becky reduced this with IRAF, and there seemed to be some remaining flatfielding/illumination/chip offsets.  I am going to reduce a test dataset with theli to compare the results.

* I am using the data from 20110403 and 20110404.  I recreated the observing logs from the printed logs that get generated automatically while at the telescope.  The spreadsheet for the logs is [here](https://docs.google.com/spreadsheets/d/1NaWwmQmGTvsl6Sk-Nn2JMtiDeAC1HD5N4Dui2z5eNxM/edit?usp=sharing).

### Identify bad files

* I moved bad images AND standard star images to junk subfolders.  I will be using PANSTARRS to solve for the ZP, so I won't be using the standard stars.

### Merging data from the run

* I copied data from 2011-04-03 and 2011-04-04 to one directory

```
/media/rfinn/hdata/MOSAIC1-1/20110403-04/
```

### Sort Files by Type

* I updated the script `INT_sort_filters.py` to make `MOSAIC_sort_filters.py`
* need to update the header keywords to reflect the mosaic data.

### Further Reduction with Theli v3

* checked bias frames to make sure WCS info was present.

```
cd BIAS
gethead CRVAL1 CRVAL2 *.fits
```

* everything looks ok

* start theli3
```
theli3 &
```

* configuration file for MOSAIC@WIYN0.9m is not correct - this file has only 8 chips instead of 16.  Contact Mischa to see if he can generate a new one.


# NEW APPROACH
2023-06-28 - Just going to run getzp with flatten to see if it works ok.

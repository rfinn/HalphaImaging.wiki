# Welcome to the Halpha Imaging wiki!

This repository houses the code that we use to reduce Halpha imaging data that was taken with the Mosaic and HDI cameras at the KPNO 0.9-m telescope.


## Code

* Program 1: uat_HDIgroupflatfiles.py
  * This program combined and normalized flats of the same filter so that noise could be subtracted out from our data. We also subtracted the overscan regions.
* Program 2: uat_HDIflattenwithdome.py
  * This program uses the combined and normalized dome flats for each filter from Program 2 in order to correct for the multiplicative effect of temperature fluctuations within the CCD and pixel to pixel variations. np.where is used to locate where the flats match with a designated filter so the files are organized by the filter. This code divides the normalized flat by the image so that the image is flattened using the dome flat. The dome results were inefficient for correcting multiplicative effects, and therefore we relied on sky flats to perform subtraction.
* Program 3: uat_HDIflattenwithsky.py
 * This program uses the combined and normalized sky flats for each filter from Program 1 in order to ensure that supersaturation of the images does not occur. Then we corrected for the multiplicative effect of temperature within the CCD and pixel to pixel variations. Just as with Program 2, this code also divides the normalized flat by the image so that the image is now flattened using the sky flat. As stated above, our sky flattened images were much more sufficient that the images that were flattened using the dome flats as such in Program 2. 
* Program 4: uat_mvshortexptime.py
  * This program moved test images to a subdirectory titled short_exptime. Images with an exposure time under 61 seconds were added to that subdirectory.
* Program 5: uat_HDIfixheader.py
  *  This program changes the headers of each .fits file so that we could use the new files as inputs for programs like Scamp & Swarp that required different headers. These new headers included basic WCS information. We also translated non-standard header keywords into more standard names (EX: CMMTOBS --> FILTER).
* Program 6: uat_zapcosmicrays.py
  * This program removes any cosmic rays in images to ensure that the image is cleaned up before we carry on with the data reduction. This code replaces the cosmic rays with dark pixels.
* Program 7: uat_astr_mosaic.py
  * This program has Scamp compute the astrometric solution and then have Swarp create image mosaics. Before running this program, be sure to run Program 1 first because the header needs to convert some header keywords to standard values and a rough WCS solution.
  *  --s runs SExtractor which outlines all galaxies in the image
  * --c runs Scamp which detects galaxies and references them to catalogues with diagnostic plots. By comparing to the reference catalogs, Scamp is able to identify coordinates for each object in the image.
  * --w--l runs Swarp which stacks the flattened images with coordinates that can be prepared to make cutouts and run profiles on individual galaxies.

## Requirements

The reduction process relies on astropy and iraf.
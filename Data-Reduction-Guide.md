### Table of Contents
###### Authors
###### Getting Set Up
###### Trim exposures
###### Remove Cosmic Rays
###### Group Flat Files
###### Flatten Images
###### Move Short Exposure Time Images
###### Fix Headers
###### Run SExtractor to detect sources in the image
###### Run scamp to solve for WCS
###### Group Files by pointing
###### Run swarp to create the mosaic images
###### Convolve images so R and Halpha have the same FWHM
###### Determine the scale factor for the R-band image
###### Make Cutouts
###### Subtract the Continuum from the H-alpha Image
###### Create a mask to eliminate other objects
###### Run SExtractor on cutouts
###### Measure photometry
###### Plot radial profiles and fit sizes


### Authors
Written by
* Natasha Collova

Edited by
* Rose Finn
* Kim Conger
* Tyler King


### Getting Set Up
 
If need be, add python codes to path by using:  

```
export PATH=$PATH:~/Users/NatashaCollova/Research/Github/H-alpha_cutouts/HalphaImaging (for example)
```

If you don’t want to add to path, specify the path to the codes when running from working directory with the fits files you want to reduce.

Alternatively, you can pull the codes from the following github repository:

```linux
git pull rfinn/HalphaImaging/*
```

In working directory containing .fits files, make a junk directory to put pointing tests, focus frames, and bad exposures that you want to eliminate from the reduction process. 

NOTE: Use hedit in pyraf OR edhead (from gethead package - does not use iraf) if you need to edit the header (don’t use fits.writeto, etc., as doing so will rearrange the header info and the codes won’t be able to read in the file). Here’s a link on how to use hedit: http://stsdas.stsci.edu/cgi-bin/gethelp.cgi?hedit 



### Trim exposures

The first step of the reduction process is to trim the overscan region of the CCD. 

Start pyraf → If need be, activate astroconda by doing the following (may need to type ur_setup before this also): 

```linux
conda create -n iraf27 python=2.7 stsci pyraf iraf
source activate iraf27 
pyraf 
```

(To deactivate iraf27 environment: type source deactivate)


```linux
imred
ccdred
epar ccdproc
```

Enter the following parameters:
* Images: c*.fits[1]
* %c%tr%*.fits 
* ccdtype: leave blank 
* biasec: [4100:4150,1:4150] 
* trimsec: [1:4095,1:4109] 
* Set everything to be no except 'trim' and 'overscan' 
* Press 'Execute' 

![](https://github.com/rfinn/HalphaImaging/blob/master/wiki_images/epar_ccdproc.png)

To exit pyraf and return to terminal, type .exit

NOTE: The following programs will require ipython. To exit this feature at any time, hold ctrl d

To run a code through terminal example:
```linux
 python ~/path/to/directory/containing/code --help 
```
--help allows you to see the possible argument parameters that may be needed to run the code on certain fits files/do different things depending on what code it is.

*NOTE: Periodically, you have have to enable Ureka by typing ur_setup and if there are module errors, you may have to disable Ureka by typing ur_forget (this happens quite often). *

### Remove Cosmic Rays

Before running, be sure to type ur_forget, as this program does not support iraf. Make note as well that, depending on where you saved the python codes, you specify the path in the command line before typing the program name (this instruction applies to all programs below).

```
uat_zapcosmicrays.py
```
This program removes any cosmic rays in images to ensure that the image is cleaned up before we carry on with the data reduction. This code replaces the cosmic rays with dark pixels. 

Output: ztr*.fits

### Group Flat Files

This program combines and normalizes both the dome flats and sky flats. Specifically, this program takes trimmed flat files, normalizes them and stores the output file name as ndomeflat*.fits or nskyflat*.fits. The code that groups flat files is called uat_HDIgroupflatfiles.py

### Flatten Images

There are two routines that flatten the images, one titled 

```linux
uat_HDIflattenwithdome.py 
```
and 

```linux
uat_HDIflattenwithsky.py. 
```
Run both and determine which type of flat (either dome flats or sky flats) flatten the images the best. This can be determined by running a vector plot on the flattened images and comparing one to the other. You can do this by pressing the pressing the “v” key across the image in two different spots in ds9 (open in ipython by typing !ds9&). The “flattest” looking vector plot for either flat type should be the flat used to flatten the images. 

Input for both: ztr*.fits

Output for dome: dztr*.fits

Output for sky: fztr*.fits

Presently, uat_flattenwithdome.py has been most successful - defer to this program if able, else you may not be able to proceed to following steps. If you are hoping to reduce data from a night not including dome flats, try copying another evening's dome flats into the non-domeflat evening, as these flats will effectively represent the flats you would have captured.

### Move Short Exposure Time Images

Move Short Exposure Times: Run uat_mvshortexptime.py to eliminate short and useless exposure times that you don’t want to include in the reduction process. The code is set to eliminate exposures that are less than 61 seconds. ( You don’t always have to run this because sometimes you might wanna include the short exposures..so this one is up to you). The majority of these exposures are bias frames, focus frames, pointing frames, standard frames, and dark frames, which we usually do not want to include in our analysis.


### Fix Headers

8) Fix Headers: The HDI camera at the Kitt Peak 0.9m doesn’t include essential information to be read by SCamp and SWarp later on, so this code cleans up the headers so that the fits files can be read into those programs. The new headers contain WCS information and change some things like CMMTOBS → FILTER, etc (more standard). Run uat_HDIfixheader.py to do this.

Input: cftr*.fits or cdtr*.fits

Output: hcftr*.fits (puts an h in front of file name)

NOTE: The default files for SCamp and SWarp on our COMA server are in HalphaImaging/astromatic as of now, but if you have them someplace else, you have to specify with the argument when running the code.

NOTE: Before running the next program, make sure to install Xcode and SExtractor. We need to install Xcode because SExtractor needs the C compiler from it. Also, make sure that the CATALOG_TYPE is ’FITS_1.0’ in ’default.sex.hdi’ and ’default.sex.sdss’. Type sex -d to see the default for sextractor in terminal.

### Run SExtractor to detect sources in the image

9) Run Sextractor: (In xterm window if need be if running locally). This program outlines every object in the images by using the WCS information along with the Sextractor program. It runs on fits files that have an exposure of more than 30 seconds. Run the code: uat_astr_mosaic.py --s --d ‘ (wherever directory is, default is specified in the first note above)’.

Input: hcftr*fits

Output: hctfr*check.fits and hcftr*.cat

### Run scamp to solve for WCS

10) Run SCamp: This program stacks images of the same pointing. Run the program: uat_astr_mosaic.py --scamp. 

Output: hcftr*.head

### Group Files by pointing

11) Sort fits files by pointing: This program creates folders of pointings that will be used as inputs for SWarp to create outputs such that the filters align with one another for each pointing. Run the program: uat_HDIsortobjects.py. You need to enable ureka for this code so type: ur_setup. 

### Run swarp to create the mosaic images

12) Run SWarp: This program lines up each pointing for each filter. The arguments you give it to run SWarp on is created from the previous uat_HDIsortobjects.py code. Run the following program as such (an example): 

**Be sure to use R-band as the refimage** (The refimage is the reference image that the other filters should be centered on).
```
uat_astr_mosaic.py --swarp --l pointing-1_R 
```
This creates pointing-1_R.coadd.fits
```
uat_astr_mosaic.py --swarp --l pointing-1_ha4 --refimage pointing-1_R.coadd.fits
uat_astr_mosaic.py --swarp --l pointing-1_R --refimage pointing-1_R.coadd.fits
```
*Be sure to open each coadd.fits in ds9 so that you can blink between all the filters and make sure they are aligned with one another. *

### Convolve images so R and Halpha have the same FWHM

13) Convolve: *Supposed to run uat_convolve.py to account for poor seeing but this is still under construction :))*

NOTE: Depending on your preference, you can either subtract the continuum first, then make cutouts, or vice versa. The following is for if you make cutouts from the mosaics, and then subtract the continuum. 


### Determine the scale factor for the R-band image

13.5) Quantitatively find Subtraction Scale: If you don’t want to quantitatively find the scale and want to eyeball it, skip this step. Run uat_sextractor_2image.py, and this will output a figure that displays the average ratio to scale the R-band image. 

From within ipython:
```
%run ~/github/HalphaImaging/uat_sextractor_2image.py --image1 pointing-16_R.coadd.fits --image2 pointing-16_ha4.coadd.fits --plot --imagedir './'
```
Then type:
```
show()
```
![what does this do?](https://github.com/rfinn/HalphaImaging/raw/master/wiki_images/pointing-4_ha4-filter-ratio.png)


### Make Cutouts

14) Make Cutouts: Since we just subtracted and extracted the pure Ha, when you feed in the Ha image feed in the CS.fits file not Ha.fits. The default for catalog is specified in the header of this code. Run the following program as such, uat_make_cutouts.py, for example:
```
%run ~/github/HalphaImaging/uat_make_cutouts.py --image pointing-1_ha4.coadd.fits --filter Ha --nhalpha 4 --prefix pointing-1 --catalog ~/Research/SummerResearch2017/nsa_v0_1_2.fits  
```
(even if doing R band cutouts still need to include the nhalpha flag or else an error about a wrong local variable assignment, because nhalpha is a flag that will only make cutouts for galaxies at a certain redshift)

Output: pointing-1-NSAID-Ha.fits or pointing-1-NSAID-R.fits

OR: You can make both Ha and R cutouts at the same time, using the uat_make_both_cutouts code *Be sure to type ur_forget before running*:
```
%run ~/github/HalphaImaging/uat_make_both_cutouts.py --Rimage pointing-1_r.coadd.fits --Haimage pointing-1_ha4.coadd.fits --nhalpha 4 --prefix pointing-1
```
### Subtract the Continuum from the H-alpha Image

15) Subtract Continuum: In order to get the pure Ha, you need to scale the R-band image up to the Ha image so that when you subtract R from Ha, you don’t over subtract the image and get completely nothing. To subtract the continuum, run the following code for example, uat_subtract_continuum.py: (The default scale is .0445 but you will be prompted the option to change this, a display should pop up and if it doesn’t go into ipython and ur_setup or ur_forget, play around with it) SCALE WITH RATIO NUMBER FOUND IN PREVIOUS STEP!
```
%run ~/github/HalphaImaging/uat_subtract_continuum.py --id idnumber_foundusingls --scale .0415 --pointing pointing-1
```

Output: pointing-1-CS.fits 

NOTE: For Summer 2017 we had 3 filters, r, R, and ha so I only included R and ha and ditched r because for one the subtraction looked a little funky everytime I tried doing it.

IMPORTANT NOTE: If the cutout is made but the sizes aren’t the same when you go to subtract, redo make cutouts for both filters at the same time to make sure that both cutout sizes are the exact same size.

### Create a mask to eliminate other objects
       
16) Mask non-galaxies in R-band: We only do this for R-band because R-band will pick up way more unnecessary things that we need to mask. Need to do this in ipython in order for display to show. This code will mask the things that we don’t want in our cutout because it may greatly affect our future profiles. Need to feed in cutouts from each pointing using the following code, uat_mask_all.py. Type in the following for example:
```
%run /github/HalphaImaging/uat_mask_all.py --pointing pointing-1-
```
or, to create a mask for one image only:
```
 %run ~/github/HalphaImaging/uat_mask.py --image pointing4-88353-R.fits
```
The above will grab all the R-band cutouts for each pointing and loop through all of them.

Make sure that the galaxy itself is not masked out.  You can move the cursor over the mask image to identify a object that you want to remove from the mask.

Output: pointing-1-NSAID-mask.fits 

### Run SExtractor on cutouts

17) Run SExtractor on cutouts: We need to get .cat files for cutouts so that we can use the   SExtractor output information regarding effective radii as inputs for our starting/ending places for measuring the morphology of a given galaxy. Run the code: uat_sextractor_2image.py like so:
```
 %run ~/github/HalphaImaging/uat_sextractor_2image.py --image1 pointing-1-118647-R.fits --image2 pointing-1-118647-R.fits 
```
(then need to run again to create the CS.cat file)
```
 %run ~/github/HalphaImaging/uat_sextractor_2image.py --image1 pointing-1-118647-R.fits --image2 pointing-1-118647-CS.fits
```
Output: check.fits and .cat 

### Measure photometry

18) Measure photometry: We want to place down ellipses over R and Ha cutouts as to measure the surface brightness of both by calculating the flux/Area of each ellipse to quantify the surface brightness and make radial profiles later on; this code will use the SExtractor catalog info from the last code to place these ellipses down over the galaxy in each filter. This code will fit an ellipse to the image, measure the flux in concentric circular apertures, and write out flux vs. semi-major axis. Run the following code: uat_measure_ellip_phot.py. Type in the following for example:
```
%run /github/HalphaImaging/uat_measure_ellip_phot.py --imfile pointing-1-118647-R --mask pointing-1-118647-mask.fits --plot

%run /github/HalphaImaging/uat_measure_ellip_phot.py --imfile pointing-1-118647-CS --mask pointing-1-118647-mask.fits --plot
```
Output: _phot.dat

![](https://github.com/rfinn/HalphaImaging/blob/master/wiki_images/Screen%20Shot%202018-06-14%20at%202.16.26%20PM.png)

![](https://github.com/rfinn/HalphaImaging/blob/master/wiki_images/Screen%20Shot%202018-06-14%20at%202.16.02%20PM.png)

Note that the final ellipse Semi-Major Axis might be considerably larger than that of the centered galaxy, such as above. Because the program creates ellipses of increasing size and plots the enclosed flux as a function of the size (i.e. SMA), there will be a region of the plot where the points begin to form a plateau - around this spot is where the galaxy-space division is, and any positive slope in this plateau as the ellipse increases is due to encircled stars that were not well-masked.



### Plot radial profiles and fit sizes

19) Make profiles: This code will take the measured fluxes from each ellipse from the previous code to compile radial profiles of each galaxy cutout. Run the program titled: uat_fit_profile.py. Type in the following for example (Type show() to pull up the created profile):
```
%run ~/github/HalphaImaging/uat_fit_profile.py --cluster pointing-1 --id 118647 
```
Output ex.: pointing-1-118647-radial-profile.png







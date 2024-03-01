# This is a guide for running the reduction scripts individually #
Better to use processHDI.py

### Table of Contents 
###### [Authors](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#authors-1)
###### [Getting Set Up](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#getting-set-up-1)
###### [Move Junk Files](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#move-bad-files-1)
###### [Trim Exposures](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#trim-exposures-1)
###### [Remove Cosmic Rays](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#remove-cosmic-rays-1)
###### [Group Flat Files](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#group-flat-files-1)
###### [Flatten Images](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#flatten-images-1)
###### [Move Short Exposure Time Images](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#move-short-exposure-time-images-1)
###### [Fix Headers](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#fix-headers-1)
###### [Run SExtractor to detect sources in the Image](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#run-sextractor-to-detect-sources-in-the-image-1)
###### [Run Scamp to solve for WCS](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#run-scamp-to-solve-for-wcs-1)
###### [Group Files by Pointing](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#group-files-by-pointing-1)
###### [Run Swarp to create the mosaic images](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#run-swarp-to-create-the-mosaic-images-1)
###### [Convolve images so R and Halpha have the same fwhm](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#convolve-images-so-r-and-halpha-have-the-same-fwhm-1)
###### [Determine the scale factor for R-band filter](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#determine-the-scale-factor-for-the-r-band-image)
###### [Make Cutouts](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#make-cutouts-1)
###### [Subtract the continuum from the Halpha Image](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#subtract-the-continuum-from-the-h-alpha-image)
###### [Create a mask to eliminate other objects](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#create-a-mask-to-eliminate-other-objects-1)
###### [Run SExtractor on cutouts](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#run-sextractor-on-cutouts-1)
###### [Measure Photometry](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#measure-photometry-1)
###### [Plot radial profiles and fits sizes](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide#plot-radial-profiles-and-fit-sizes)


### Authors
Written by
* Natasha Collova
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

### Move Bad Files

**uat_myjunk.py** <p> Move junk files (focus, test, bad images, etc) to a subdirectory called junk.  Create a file called junkfiles that lists the image numbers to move.  You can use 0001-0010 to get rid of 1 through 10.
```
usage: uat_mvjunk.py [-h] [--filename FILENAME]

Reads in images numbers and moves images to a subdirectory called junk. File
should contain 4 digit numbers that uniquely identify the image. Ranges can be
specified on one line using a dash. 
For example: 
0001 
0034-0042

optional arguments:<br>
  -h, --help           show this help message and exit 
  --filename FILENAME  file containing list of image numbers to move to junk.
                       Default filename is junkfiles.

### Trim exposures

The first step of the reduction process is to trim the overscan region of the CCD.  In the 

```
usage: uat_HDIoverscantrim.py [-h] [--filestring FILESTRING]
                              [--irafbiassec IRAFBIASSEC]
                              [--iraftrimsec IRAFTRIMSEC]
```

NOTE: The following programs will require ipython. To exit this feature at any time, hold ctrl d

To run a code through ipython example:
```linux
 %run ~/path/to/directory/containing/code --help 
```
--help allows you to see the possible argument parameters for running or changing the output of the code.



### Remove Cosmic Rays

BMake note as well that, depending on where you saved the python codes, you specify the path in the command line before typing the program name (this instruction applies to all programs below).

```
uat_zapcosmicrays.py
```
This program removes any cosmic rays in images to ensure that the image is cleaned up before we carry on with the data reduction. This code replaces the cosmic rays with dark pixels. 

Output: ztr*.fits

### Group Flat Files
(ur_setup not necessary)
This program combines and normalizes both the dome flats and sky flats. Specifically, this program takes trimmed flat files, normalizes them and stores the output file name as ndomeflat*.fits or nskyflat*.fits. 

```linux
uat_HDIgroupflatfiles.py
```

### Flatten Images

(ur_setup not necessary for uat_HDIflattenwithdome.py)

There are two routines that flatten the images:

```linux
uat_HDIflattenwithdome.py 
```

```linux
uat_HDIflattenwithsky.py 
```
Presently, uat_flattenwithdome.py has been most successful - defer to this program if able, else you may not be able to proceed to following steps. As such, the programs below are tailored to dome flats. If you are hoping to reduce data from a night (evening X) not including dome flats, try copying another evening's dome flats into evening X's directory, as these flats effectively represent the pixel variance affecting evening X's images.

Once both programs are functioning, it is ideal to run both and determine which type (either dome flats or sky flats) best flattens the image. Do so by running a vector plot on the flattened images and comparing them (press the “v” key across the image in two different spots in ds9 (open in ipython by typing !ds9&)). The “flattest” looking vector plot for either flat type should be the flat used to flatten the images. 

Input for both: ztr*.fits

Output for dome: dztr*.fits

Output for sky: fztr*.fits

### Move Short Exposure Time Images

(ur_setup is necessary) 

```linux
uat_mvshortexptime.py --filestring "dztr"
```

The code is set to eliminate exposures, i.e. move them to a new folder that are less than 61 seconds. (This step is not necessary, as for your purposes you may prefer to include the short exposures). The majority of these exposures are bias frames, focus frames, pointing frames, standard frames, and dark frames, which we usually do not want to include in our analysis.


### Fix Headers

(ur_setup is necessary)
```linux
uat_HDIfixheader.py --filestring "dztr"
```
The HDI camera at the Kitt Peak 0.9m doesn’t include essential information to be read by SCamp and SWarp later on, so this prepares the fits headers for those programs. The new headers contain WCS information and change some things like CMMTOBS → FILTER, etc. (more standard).

Input: dztr*.fits or dftr*.fits

Output: hdztr*.fits (puts an h in front of file name)

The default files for SCamp and SWarp on our COMA server are in HalphaImaging/astromatic as of now, but if you have them someplace else, you have to specify with the argument when running the code. (/home/share/research/astromatic/)

Before running the next program, install Xcode and SExtractor. We need to install Xcode because SExtractor needs the C compiler. Also, make sure that the CATALOG_TYPE is ’FITS_1.0’ in ’default.sex.hdi’ and ’default.sex.sdss’. Type sex -d to see the default for SExtractor in terminal. (Note for Coma users: these programs should already be installed.)

### Run SExtractor to detect sources in the image

```linux
uat_astr_mosaic.py --s --filestring "hdztr"
```

(If running locally, use xterm window.) This program outlines every object in the images by using the WCS information along with the Sextractor program. It runs on fits files that have an exposure of more than 30 seconds.

Input: hdztr*fits

Output: hdztr*check.fits and hdztr*.cat

### Run SCamp to solve for WCS

```linux
uat_astr_mosaic.py --scamp --filestring "hdztr"
```

This program stacks images of the same pointing and corrects for geometric distortion.

Output: hdztr*.head

### Group Files by pointing

(ur_setup is necessary)

```linux
uat_HDIsortobjects.py --filestring "hdztr"
```

Sort fits files by pointing: this program creates folders of pointings that will be used as inputs for SWarp to create outputs such that the filters align with one another for each pointing.

### Run SWarp to create the mosaic images

SWarp aligns each pointing for each filter. The arguments to run this program are created from the previous uat_HDIsortobjects.py code. Run the following program as such (we use pointing-1 as an example)...

**Be sure to use R-band as the refimage** (The refimage is the reference image that the other filters should be centered on).

```
uat_astr_mosaic.py --swarp --l pointing-1_R 
```

This creates pointing-1_R.coadd.fits

```
uat_astr_mosaic.py --swarp --l pointing-1_ha4 --refimage pointing-1_R.coadd.fits
uat_astr_mosaic.py --swarp --l pointing-1_R --refimage pointing-1_R.coadd.fits
```

*Before proceeding, it is beneficial to open each coadd.fits in ds9 so that you can blink between all the filters and make sure they are aligned with one another. Z-scale is quickest.*

### Convolve images so R and Halpha have the same FWHM

UNDER CONSTRUCTION

NOTE: Depending on your preference, you can either subtract the continuum first, then make cutouts, or vice versa. The following is for if you make cutouts from the mosaics, and then subtract the continuum. 

### Determine the scale factor for the R-band image

Quantitatively find subtraction Scale. Alternatively, you can eyeball it and skip this step. The output consists of a figure that displays the average ratio to scale the R-band image. 

The example features pointing-16, but of course you can insert your own pointing number.

In ipython:
```
%run ~/github/HalphaImaging/uat_sextractor_2image.py --image1 pointing-16_R.coadd.fits --image2 pointing-16_ha4.coadd.fits --plot --imagedir './'
```
Then type:
```
show()
```
![](https://github.com/rfinn/HalphaImaging/raw/master/wiki_images/pointing-4_ha4-filter-ratio.png)


### Make Cutouts

The default for catalog is specified in the header of this code. Run the following program as such (pointing-1 as example):
```
%run ~/github/HalphaImaging/uat_make_cutouts.py --image pointing-1_ha4.coadd.fits --filter Ha --nhalpha 4 --prefix pointing-1 --catalog ~/Research/SummerResearch2017/nsa_v0_1_2.fits  
```
(Because nhalpha is a flag that will only make cutouts for galaxies at a certain redshift, do not skip this step when completing R-band cutouts.)

Output: pointing-1-NSAID-Ha.fits or pointing-1-NSAID-R.fits

OR: You can simultaneously create both Ha and R cutouts using the uat_make_both_cutouts code. 

*Exit ipython and type ur_forget before running!*

```
%run ~/github/HalphaImaging/uat_make_both_cutouts.py --Rimage pointing-1_R.coadd.fits --Haimage pointing-1_ha4.coadd.fits --nhalpha 4 --prefix pointing-1
```
### Subtract the Continuum from the H-alpha Image

In order to get the pure Ha, you need to scale the R-band image with the Ha image so that when you subtract R from Ha, you don’t over subtract the image. To subtract the continuum (SCALE WITH RATIO NUMBER FOUND IN PREVIOUS STEP!):

```
%run ~/github/HalphaImaging/uat_subtract_continuum.py --id idnumber --scale .0415 --pointing pointing-1
```

Output: pointing-1-CS.fits 

If the cutout is made but the sizes aren’t the same when you go to subtract, try make cutouts for both filters.

![](https://github.com/rfinn/HalphaImaging/blob/master/wiki_images/reduction_panels.png)

### Create a mask to eliminate other objects
       
Only includes R-band because this filter will detect many sources of noise (e.g. foreground stars). This code will mask unwanted objects in our cutout because it may greatly affect our future profiles. Input cutouts from each pointing using the following code (in ipython):

```
%run ~/github/HalphaImaging/uat_mask_all.py --pointing pointing-1-
```
Or, to create a mask for one image only:
```
 %run ~/github/HalphaImaging/uat_mask.py --image pointing-4-88353-R.fits
```
uat_mask_all.py grabs all R-band cutouts for each pointing and loops through.

Make sure that the galaxy itself is not masked out. You can move the cursor over the masked image to identify an object that you want to remove from the mask.

Output: pointing-1-NSAID-mask.fits 

### Run SExtractor on cutouts

We need to get .cat files for cutouts so that we can use the SExtractor output information regarding effective radii as inputs for our starting/ending places for measuring the morphology of a given galaxy. Run the code: uat_sextractor_2image.py like so:

*Since we just subtracted and extracted the pure Ha, when you feed in the Ha image be sure to type CS.fits file (CS represents "Continuum Subtracted").*

```
 %run ~/github/HalphaImaging/uat_sextractor_2image.py --image1 pointing-1-118647-R.fits --image2 pointing-1-118647-R.fits 
```
(Run again to create the CS.cat file)
```
 %run ~/github/HalphaImaging/uat_sextractor_2image.py --image1 pointing-1-118647-R.fits --image2 pointing-1-118647-CS.fits
```
Output: check.fits and .cat 

### Measure photometry

We want to place down ellipses over R and Ha cutouts as to measure the surface brightness of both by calculating the flux/Area of each ellipse to quantify the surface brightness and make radial profiles later on; this code will use the SExtractor catalog info from the last code to fit an ellipse to the image, measure the flux in concentric circular apertures, and plot the flux vs. semi-major axis. Type in the following for example:
```
%run ~/github/HalphaImaging/uat_measure_ellip_phot.py --imfile pointing-1-118647-R --mask pointing-1-118647-mask.fits --plot

%run ~/github/HalphaImaging/uat_measure_ellip_phot.py --imfile pointing-1-118647-CS --mask pointing-1-118647-mask.fits --plot
```
Output: _phot.dat

Note that the final ellipse's Semi-Major Axis might be considerably larger than that of the centered galaxy, such as above. As a consequence there will be many more data points on the above plot than those representing only the centered galaxy. This problem arises because SExtractor miscalculates the size of R90, which is the "radius" supposed to encapsulate 90% of the galaxy's total flux. To manually insert a value for the maximum ellipse's SMA, use --rmax _value_, the value being a multiple of SExtractor's R90. The default value is 6 x R90, so if the aperture is particularly large try value < 6. For consistency, customize rmax for r-band and CS images to yield apertures with similar dimensions!

![](https://github.com/rfinn/HalphaImaging/blob/master/wiki_images/pointing_1_118647_ha4.png)
![](https://github.com/rfinn/HalphaImaging/blob/master/wiki_images/pointing_1_118647_ha4_plot.png)

Alternatively, because the program creates ellipses of increasing size and plots the enclosed flux as a function of the size (i.e. SMA), there will be a region of the plot where the points begin to form a plateau - around this spot is the galaxy-space division, and any positive slope in this plateau as the ellipse increases is due to encircled stars that were not well-masked. This technique is helpful for estimating, but for a more thorough plot the above is best.

![](https://github.com/rfinn/HalphaImaging/blob/master/wiki_images/Screen%20Shot%202018-06-14%20at%202.16.26%20PM.png)

![](https://github.com/rfinn/HalphaImaging/blob/master/wiki_images/Screen%20Shot%202018-06-14%20at%202.16.02%20PM.png)

### Plot radial profiles and fit sizes

This code will take the measured fluxes from each ellipse from the previous code (which are plotted above) to compile radial profiles of each galaxy cutout. Run the program titled: uat_fit_profile.py. Type in the following for example (Type show() to pull up the created profile):
```
%run ~/github/HalphaImaging/uat_fit_profile.py --cluster pointing-1 --id 118647 
```
Output ex.: pointing-1-118647-radial-profile.png

![](https://github.com/rfinn/HalphaImaging/blob/master/wiki_images/Screen%20Shot%202018-06-26%20at%204.49.58%20PM.png)





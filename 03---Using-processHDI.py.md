## Update Your HalphaImaging git repository ##

```
cd ~/github/HalphaImaging
git pull
```

or clone the directory if you don't already have it

```
cd ~/github

git clone https://github.com/rfinn/HalphaImaging.git
```

## Make a list of junk files ##

This could be pointing check, saturated sky flats, tracking problem, etc.

Create a file that has:
- a prefix (o, b, f for object, bias, flat)
- followed by a 4-digit number that identifies the file

``` 
f 0060-0068 
o 0074 
b 0100-0153
```



## Move junk files ##
I use the program uat_mvjunk.py to move the bad files into a subdirectory called junk.

```
python ~/github/HalphaImaging/python3/uat_mvjunk.py --help
usage: uat_mvjunk.py [-h] [--filename FILENAME]

Reads in images numbers and moves images to a subdirectory called junk. File should contain 4 digit numbers that uniquely identify the image. Ranges can be specified on one line
using a dash. For example: 0001 0034-0042

options:
  -h, --help           show this help message and exit
  --filename FILENAME  file containing list of 4-digit image numbers to move to junk. Default filename is junkfiles.

```

To run the program, move to the data directory for a particular night and type:
```

python ~/github/HalphaImaging/python3/uat_mvjunk.py
```

## Run processHDI.py through fixing headers ##
```
rfinn@localhost:/mnt/qnap_home/rfinn/Halpha/raw/HDI/virgo-allfiles-2017$ python ~/github/HalphaImaging/processHDI.py --help
usage: processHDI.py [-h] [--trim] [--zap] [--groupflat] [--flatwdome]
                     [--fixheader] [--astr]

Reduce HDI data, trim through scamp

optional arguments:
  -h, --help   show this help message and exit
  --trim       trim images
  --zap        run cosmic ray reject (this takes a long time)
  --groupflat  group files by filter and create normalized flats
  --flatwdome  flatten images with dome flats
  --fixheader  fix headeer to get files ready for scamp.
  --astr       run sextractor, scamp, and group files. best to do this on all
               files from an observing run at once.


```
So the specific command to process the images through fixing the header is:

```
python ~/github/HalphaImaging/processHDI.py --trim --zap --groupflat --flatwdome --fixheader 
```

Getting a  "Linear transformation matrix is singular." notice.  Seems to be proceeding out though.  Maybe an issue with the wcs header?

## Move all files from a run to one directory ##

For example
```
mkdir virgo-allfiles-2017
mv 20170519/hd*.fits virgo-allfiles-2017
mv 20170520/hd*.fits virgo-allfiles-2017
...
```

## Run Source Extractor, Scamp, and Group Files ##
> [!NOTE]
> When running on the virtual machine virgo, I keep getting weird display issues that seem to be remedied by logging out and then logging back in.  When in this funky mode, scamp seems to NOT generate any diagnostic plots.  Therefore, I recommend logging out and back in BEFORE running this step.


### Need to do some checking here.  

Make sure you haven't included any bad files accidentally.  gethead is useful here.  For example:

```
gethead FILTER h*o00.fits
```
This let me pull out a few images taken in the V band filter - don't really care about these.  I also found some focus files that weren't removed.
```
gethead OBJECT h*o00.fits
```
make sure everything is named correctly.  If you need to change the OBJECT field (or any other field in the header), use pyraf.  On new laptop:

```
source activate iraf27
pyraf
hedit hdztrc8906t0032o00.fits OBJECT sa96_409
.exit
conda deactivate
```
or using wcstools **sethead**

```
sethead hdztrc8908t00{42..55}o00.fits OBJECT='LM_4'
```
Then check for any remaining images with anamolously short exposure times.  Move them to junk/ if necessary.

```
gethead EXPTIME h*o00.fits
```

I have also found cases where the object name wasn't changed, so a bunch of different objects have the wrong/same object name.  I found this by looking at the output from:

```
 gethead FILTER OBJECT EXPTIME h*o00.fits |grep pointing_012
```
I saw the normal pattern of alternating r and h-alpha images, followed by a bunch of shorter exposure times (that were actually standard star observations).

So the moral of the story is to spend a significant amount of time to check through the image list.

### Look for any remaining bad/not useful images

* for example, the 2020 data still had standard stars mixed in, so I moved those to a standards/ directory.
* the 2020 data also has partial coverage for a number of fields (e.g. pointings 7, 25, 35).  Moved these to partial-coverage subdirectory
* short exposure times - like 15 sec calibrations - should get moved to subdirectory.

```
python ~/github/HalphaImaging/python3/move_short_exposures.py  --filestring h
```

### Run Source Extractor and Scamp
- if all the file lists look good, and you have logged out and back in to reset the display, you should be ready to run source extractor and scamp

```
cd virgo-allfiles-2017
python ~/github/HalphaImaging/processHDI.py --se
```
then run scamp
```
python ~/github/HalphaImaging/processHDI.py --scamp
```
Keep an eye on the number of sources returned in the scamp catalogs.  We should get several hundred to several thousand, but NOT hundreds of thousands!  

As for the reference catalog, I have used SDSS-R9.  I have also tried PPMX for regions outside the SDSS footprint.  PANSTARRS would be great if I can get the latest version of scamp installed.


### Review Diagnostic Plots
```
cp *.png ~/research/Halpha/temp/.
cp *.xml ~/research/Halpha/temp
```
- then I scp them to my mac (can't scp directly from /mnt/qnap_home for some reason...)
- open xml file in topcat - lots of info here



### Scamp is Using SDSS-R9 by Default

- this will need to be changed when running on fall groups - no sdss coverage
- also, standard stars are often outside SDSS; not critical
- will need to experiment to find best alternative
- from scamp manual


_The default catalogue ASTREF CATALOG is USNO-B1. It is not the best in terms of astrometric accuracy. It is however still currently the densest all-sky catalogue available, and is generally the most appropriate for calibrating deep-sky optical images at high-galactic latitude. Alternatively, GSC-2.3 often does a better job, especially in regions of high stellar densities. 2MASS is an infrared catalogue particularly appropriate for all observations conducted at wavelengths past 1 micron; it also generally fares better than USNO-B1 with most optical images. If, by chance, your observations fall in the 35% of the sky covered by the SDSS-R9, you should definitely use the latter. PPMX and UCAC-4 are the preferred catalogues for shallow exposures (brighter than 16th mag), whereas TYCHO-2 should be reserved for the smallest telescopes and cameras+objectives with a field of view  10 sq.deg._

> [!NOTE]
> PANSTARRS is available in the latest version of scamp, and this would be ideal.  however, I wasn't able to get it to compile (atlassssss).


### UPDATE - JAN 2021

I installed scamp from github, and now have version 2.10 on the virgo vms and on my laptop.  This has GAIA-EDR3 catalogs, and this is what I am using on the INT Feb 2019 data.  

### Update on 2021-03-05

* I am rerunning HDI data using GAIA EDR3 catalog.  Also doing the sky subtraction differently.  Namely, subtracting a constant median value and not modeling the sky with swarp. The files are in 
```
/mnt/qnap_home/rfinn/Halpha/raw/HDI/
```  
Then there are directories that have all the reduced data for each year, e.g. virgo-allfiles-2017.

* In the 2018 data, the filter names have the pointings in them! Also had a few files with object=pointing - had to reset those too. How did I not find this the first time through?  Need to rerun sextractor and then redo scamp...
* In 2020 data, there was one file with the filter set to ha rather than ha4.  Again, how did I not find this the first time through?
```
sethead hdztrc8193t00{87..96}o00.fits OBJECT="pointing-57"
```
```
 sethead hdztrc8905t0081o00.fits FILTER='ha4'
```

## Subtract median from images

this will run ~/github/HalphaImaging/python3/subtract_median.py to subtract a constant median sky level before sending this to swarp. (Actually calls routine  subtract_median_sky in imutils.py).  This routine masks out objects, and then grows the mask, so the median *should* be reliable...

> [!NOTE] 
> You can have subtract_median.py overwrites the input files, rather than creating a "m"+filename.  just to save disk space, by setting --overwrite flag.

```
python ~/github/HalphaImaging/processHDI.py --submed
```

This will also sort the filenames into groups for each pointing, using the "mh" files rather than the h files.


You need to then copy the scamp headers to they match the mh* prefix of the median-subtracted images so that swarp knows which header files to use.  This script just copies all of the h*.head files to mh*.head.  This is a slight waste of space, but it is also the smaller required change to make the median-subtraction process compatible with the previous reduction sequence.

```
python ~/github/HalphaImaging/python3/cphead.py
```

## Combine pointing with significant overlap

| Year | Telescope | Run | Overlapping Pointings |
|------|-----------|------|----------------------|
| 2017 | WIYN/HDI |Apr | p12, 13, but not 14|
| 2018 | WIYN/HDI |May |None|
| 2020 | WIYN/HDI | Feb | None |


## Run Swarp to combine the images ##


Be sure to use R-band as the refimage (The refimage is the reference image that the other filters should be centered on).

get all lists of input R images into a list.  For example:
```
ls pointing*_Rm > swarp_input
```
or, if images were taken in the r filter:
```
ls pointing*_rrm > swarp_input
```

You may need to add low-mass pointings if these start with different prefixes.

Make sure all of the files have images in them!
```
 wc -l pointing*_Rm
```

> [!NOTE]
> 2017 data have only 3 R-band images per pointing.  This was before we updated the procedure to take more dithers so that we get better coaddition.

Then run processHDI.py with the swarp flag set

```
python ~/github/HalphaImaging/processHDI.py --swarp --filelist swarp_input
```

On draco, I first load the correct conda environment.
```
cd /mnt/qnap_home/rfinn/halpha-processed/raw/HDI/virgo-allfiles-2017
conda activate virgo
python ~/github/HalphaImaging/processHDI.py --swarp --filelist swarp_input
```
When you are finished, check to see if swarp reports a reasonable saturation limit for each image.

```
gethead SATURATE *coadd.fits 
```

Swarp divides the coadd by the exposure time, so the new `SATURATE` values should be around 30-40k/exptime.  

On the Feb 2020 data, I was getting some *crazy* small numbers for this, and this caused problems when trying to fit the zeropoint.  Specifically, the getzp.py program runs sextractor, and sextractor will use the saturation limit in the header, even if an alternative value is given in the command line and/or default file.  The result was that the FWHM_IMAGE for all objects is zero, and of course they are all flagged as saturated.  The program getzp.py then throws all of these out because they are saturated, and nothing is left to match with the panstarrs catalog.  The reason for all this craziness is that I was feeding some crap to swarp.  Basically, I didn't go through the logs carefully enough, so I had some issues like:
* focus frames not moved to junk
* files with wrong object names (weren't entered correctly at the telescope)
* files with wrong CMMTOBS (although I changed fixheader to look at the filter wheel positions - this will need to be updated for each run to make sure the filter wheel assignments are correctly mapped to our filter...)

> [!WARNING]
> Note to self: **BE CAREFUL**

If this is a problem, you can update the `SATURATE` keyword in the header as follows, but replace the value of 100 with 40000/exptime:
```
sethead *coadd.fits SATURATE=`100`
```

### Notes/Changes when making coadds in December 2025
> [!NOTE]
> I am redoing swarp coaddition in December 2025 after finding a bug in how I was using swarp.  

- In each directory like `virgo-allfiles-2017`, I made a directory `coadds_pre_2025` and moved the old coadds there: 

```
mv *coadd*.fits coadds_pre_2025/.
``` 

- **WRONG!: r-band images are out of focus.  Had to go back and remove these and rebuild R and Ha4 coadds in Mar 2026.** For the 2017 data, I added the 2 out of 3 pointing*_r filelists to swarp_input, just in case these are useful.  I did not add pointing-13_r because it contained only one image.  Certainly I would prefer if all the HDI broadband data were in `r` instead of `R`!

- I removed the `.noback.` from the coadd name because this is standard now.  Background subtraction was done with `subtract_median.py`.

- getting the following warnings when trying to propagate header information, and wondering if this is an issue for Becky when running UAT file.  I understand that SKYMED and SKYSTD were added in `subtract_median.py`, so I could rerun this.  It could be that we added additional steps.  Will check with Becky.
```
WARNING: Keyword OBSDATE not found
WARNING: Keyword AIRMASS not found
WARNING: Keyword SKYMED not found
WARNING: Keyword SKYSTD not found
```
* check that images are aligned after making the coadds.  For example, for the 2017 data:
```
(virgo) rfinn@draco:/mnt/qnap_home/rfinn/halpha-processed/raw/HDI/virgo-allfiles-2017$ gethead CRVAL1 CRVAL2 NAXIS1 NAXIS2 *coadd.fits
pointing-10_ha4.coadd.fits   210.0065548131 38.34933963768 4516 4517
pointing-10_R.coadd.fits     210.0065548131 38.34933963768 4516 4517
pointing-1213_ha4.coadd.fits 208.1131845678 39.59534916760 6950 5026
pointing-1213_R.coadd.fits   208.1131845678 39.59534916760 6950 5026
pointing-12_ha4.coadd.fits   207.9419520530 39.56509508691 4608 4489
pointing-12_R.coadd.fits     207.9419520530 39.56509508691 4608 4489
pointing-13_ha4.coadd.fits   208.2856821601 39.61844913980 4587 4616
pointing-13_R.coadd.fits     208.2856821601 39.61844913980 4587 4616
pointing-14_ha4.coadd.fits   207.4411093101 39.89327126566 4817 4380
pointing-14_R.coadd.fits     207.4411093101 39.89327126566 4817 4380
pointing-16_ha4.coadd.fits   208.6250903164 40.32926655944 4380 4408
pointing-16_R.coadd.fits     208.6250903164 40.32926655944 4380 4408
pointing-19_ha4.coadd.fits   207.3792237088 41.52883365288 4584 4376
pointing-19_R.coadd.fits     207.3792237088 41.52883365288 4584 4376
pointing-1_ha4.coadd.fits    196.9545391985 21.14585054876 4502 4952
pointing-1_r.coadd.fits      196.9545391985 21.14585054876 4502 4952
pointing-1_R.coadd.fits      196.9542575354 21.14581638486 4502 4948
pointing-23_ha4.coadd.fits   202.2598074279 46.47430121677 4563 4372
pointing-23_R.coadd.fits     202.2598074279 46.47430121677 4563 4372
pointing-27_ha4.coadd.fits   200.7340660502 23.29622021049 4497 4506
pointing-27_R.coadd.fits     200.7340660502 23.29622021049 4497 4506
pointing-28_ha4.coadd.fits   200.6903385578 26.96391730423 4551 4718
pointing-28_R.coadd.fits     200.6903385578 26.96391730423 4551 4718
pointing-3_ha4.coadd.fits    198.0535993480 22.96996162414 4574 4614
pointing-3_R.coadd.fits      198.0535993480 22.96996162414 4574 4614
pointing-4_ha4.coadd.fits    200.6036225376 28.47104863724 4667 4666
pointing-4_r.coadd.fits      200.6036225376 28.47104863724 4667 4666
pointing-4_R.coadd.fits      200.6033982462 28.47100176809 4669 4663
pointing-6_ha4.coadd.fits    204.2318359224 31.95630460047 4598 4611
pointing-6_R.coadd.fits      204.2318359224 31.95630460047 4598 4611
pointing-7_ha4.coadd.fits    206.1224951517 35.17781238374 4610 4665
pointing-7_R.coadd.fits      206.1224951517 35.17781238374 4610 4665
```

## Gather Coadded Images ##
After this step, I like to create a subdirectory called coadds, and move the coadded images there.

```
mkdir coadds-2025DEC
mv *coadd*.fits coadds-2025DEC/.
```

## Rename the coadd files to something more descriptive

### December 2025
I am renaming and moving the images before running getzp.py and build_psf.py

From /mnt/qnap_home/rfinn/halpha-processed/raw/HDI/virgo-allfiles-2017/coadds-2025DEC

```
python ~/github/HalphaImaging/python3/VF_hdi_rename_coadd_2025.py --test --outdir /data-pool/Halpha/coadds-2025DEC/
```

When the output name and directory looks ok, then remove the `--test` flag.
```
python ~/github/HalphaImaging/python3/VF_hdi_rename_coadd_2025.py --outdir /data-pool/Halpha/coadds-2025DEC/
```
### Older Procedure
This is specific to the Virgo Filaments project.  The coadd names will include the year, instrument, date, pointing and filter.  This is necessary because I used the same pointing number to refer to different fields during different runs, meaning that for each run, I remade the finding charts starting pointing001, pointing002, etc.  We don't want to overwrite coadds, to the title needs to be unique.

```
VF-2017-05-23-HDI-p012-R.fits
```

The following script will rename the hdi coadds.  It gets the date from the equinox header, and then converts the equinox (which is in decimal years) to a string.  Note, the dates will be in UT.
```
python ~/github/HalphaImaging/python3/vf_hdi_rename_coadds.py
```

## Solve for Flux Zeropoint for each coadd ##

I moved all of the HDI coadds to
```
/mnt/qnap_home/rfinn/halpha-processed/reduced/virgo-coadds-HDI/
```

The following command will run getzp.py on each *coadd.fits image.
```
python ~/github/HalphaImaging/processHDI.py --zp 

```
To run on one file at a time:
```
python ~/github/HalphaImaging/python3/getzp.py --image pointing_008_r.coadd.fits --filter r --instrument h

```

To view the resulting zeropoints:

```
gethead PHOTZP *coadd.fits
```

## Move on to halphagui ##

- halphagui handles everything downstream of the ZP calibration, including
  - measure filter ratio
  - make continuum-subtracted Halpha image
  - build psf model for R and Halpha images
  - find galaxies on FOV
  - for each galaxy, measure
    - make mask
    - run galfit
    - run ellipse phot using galfit ellipse parameters
    - run ellipse phot using photutils ellipse parameters
    - measure lots of stuff
    - save data to fits file


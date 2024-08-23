Processing the Halpha imaging for the group survey.


# HDI

* Should I pool all of the files from a given run, or reduce each night separately???  On `Using processHDI.py` page, I pool data from a given run for Virgo after flatfielding is done, so I will stick with that.

## Fixing images with error in CMMTOBS
* I use CMMTOBS to get the filter for each image
* Becky checked and identified images with bad values (more in notes doc)

## 2014a Data

* Following intructions on [processHDI page](https://github.com/rfinn/HalphaImaging/wiki/03---Using-processHDI.py) 
* starting with `kpno2014/20140423/`

### Activate conda and move to appropriate directory

```
conda activate virgo
```

```
cd /data-pool/HalphaGroups/hdi/kpno2014/20140423
```

### Move junk files
Becky has made a file in each directory that contains the list of bad/junk files, so I should just have to run the following (after we updated the code to handle shorter file numbers in the junkfiles file.

```
python ~/github/HalphaImaging/python3/uat_mvjunk.py
```

### Pre-Checks on the Headers

Make sure the filter names are consistent.  
```
gethead FILTER1 FILTER2 CMMTOBS c*.fits
```
In 2014-04-23, we lost contact with the telescope, and some images didn't have anything for FILTER1 and FILTER2.  These probably also have issues with RA and DEC.

To check that coordinates are present (could be an issue if we lost contact with telescope):
```
gethead RASTRNG DECSTRNG c*.fits
```

If you find images that need to be fixed, you can use the following program to replace any fields whose values are "Not available" with the value from the reference image.

```
python ~/github/HalphaImaging/python3/uat_copy_header.py --image dztrc6771t0069o00.fits --ref dztrc6771t0063o00.fits --fixall
```

### processHDI.py Command Sequence
Running the following commands




```
python ~/github/HalphaImaging/processHDI.py --uat --trim --bias --groupflat --flatwdome --zap --fixheader 
```



### Merging image from all nights of a run

```
cd /data-pool/HalphaGroups/hdi/kpno2014
mkdir allnights
mv 2014042?/hz*.fits allnights/.
```

## Create combined images

### Source Extractor
Then run Source Extractor:
```
python ~/github/HalphaImaging/processHDI.py --uat --se --filestring hz
```

<!---
TODO - update SE config files to make sure all parameters that PSFex needs are measured.  See list [here](https://psfex.readthedocs.io/en/latest/GettingStarted.html). 
-->

### Run Scamp

```
python ~/github/HalphaImaging/processHDI.py --uat --scamp --filestring hz
```

### Subtract median sky
NOTE: Creates images with an `m` prefix.

```
python ~/github/HalphaImaging/processHDI.py --uat --submed
```

*** NOTE: 8/18/24 having problems running the convolution program!

### Run Source Extractor with config files for PSFEX

```
python ~/github/HalphaImaging/python3/uat_astr_mosaic.py --filestring mhz --s --psfex
```

### Measure PSF and Convolve Images to a Common PSF

The routine below will:
* gather the source extractor catalogs for all hzdb*.cat
* run psfex on the images to measure the FWHM; default is to simply measure the FWHM and printout the results
* if convolve flag set, determine the convolution kernel needed to transform each image to have the max FWHM. There are two flags, gscale and cthreshold that can be adjusted to tune the convolution; see below.
* convolve the images
* run psfex on the convolved images to confirm that the images have uniform FWHM
* print out the results.


```
python ~/github/HalphaImaging/python3/uat_convolve_images.py 
```

Currently we are scaling the `FWHM_MAX` by 0.95 because without this factor, the convolved images end up with a FWHM that is too large.  This factor can be controlled with the `--gscale `` command-line argument. The cthreshold flag sets the threshold for applying convolution to image to avoid convolving images that are sufficiently within range of the target FWHM. Images with fwhm within cthreshold pixels of fwhm_max will not have convolution applied. default value is 0.5 pixels.  For example:
```
python ~/github/HalphaImaging/python3/uat_convolve_images.py --gscale 0.92 --cthreshold 0.4
```

This will output `psfex.xml`, which contains output from `psfex` for the original images, and `gpsfex.xml`, the output from `psfex` for the convolved images.

Example output:
```
#######################################
COMPARING ORIGINAL AND FINAL FWHM
#######################################
image   fwhm    gfwhm
------------------------
hzdbtrc7688t0038o00.fits: 2.71 3.24 ratio=0.983
hzdbtrc7688t0040o00.fits: 2.45 3.31 ratio=1.002
hzdbtrc7688t0043o00.fits: 2.46 3.29 ratio=0.997
hzdbtrc7688t0044o00.fits: 2.09 3.34 ratio=1.011
hzdbtrc7688t0045o00.fits: 1.96 3.36 ratio=1.018
hzdbtrc7688t0046o00.fits: 2.59 3.25 ratio=0.985
hzdbtrc7688t0048o00.fits: 2.58 3.29 ratio=0.997
hzdbtrc7688t0049o00.fits: 2.90 3.16 ratio=0.959
hzdbtrc7688t0050o00.fits: 3.30 3.30 ratio=1.000
hzdbtrc7688t0051o00.fits: 3.03 3.06 ratio=0.927

```

### Copy Scamp headers
When running after convolution:
```
python ~/github/HalphaImaging/python3/cphead.py --addprefix g
```

If not running after convolution but you have done the median subtraction:
```
python ~/github/HalphaImaging/python3/cphead.py --addprefix m
```


### Run Swarp
First, group the new files

```
python ~/github/HalphaImaging/python3/uat_HDIsortobjects.py --filestring gmh
```

Then run swarp on each filegroup
```
python ~/github/HalphaImaging/processHDI.py --uat --swarp
```

## 2014 run notes (Becky)
* need to standardize file names
* some files were taken for photometric calibration of MOSAIC images, including N1: file hzdbtrc6771t0054o00; NRGb301-03, N2: files hzdbtrc6772t0035o0035,36: NRGb032-02. We can dispose of these.
* NRGb151-h01 imaged on n3 and n4. n3 data is logged as poor, so we may want to cut those images: hzdbtrc6773t0030o00-hzdbtrc6773t0047o00
* NRGb385-h02 probably should be named NRGb385-h01 for consistency (?) -check
* N3: Files c6773t0045,46,47. had wrong field name: should be NRGb331 rather than NRGb151-h01
* 3 nights contain repeated observation of NRGs331 field that contained a spot with halpha emission and no R in mosaic imaging. N1: c6771t0069o00.fits, c6771t0070o00.fits, R, Ha (These were removed via junkfiles because coordinates were lost - we could add back in) N2: hzdbtrc6772t0073o00- hzdbtrc6772t0079o00: 4 R, 3 Ha N3: 6773t0045-59, BVR
* N3: files 48, 49, 56-59 disappeared. In bias and trim directories, but not in flattened! Also, no B,V domeflats that night - use the ones from N4. 
* Need to add B filter to codes!


## 2015a Data 

Becky starts 20240708 

* Following instructions on [processHDI page](https://github.com/rfinn/HalphaImaging/wiki/03---Using-processHDI.py) and 2014a Data (above)
* starting with `kpno2015/20140415/`

#### Activate conda and move to appropriate directory

```
conda activate halpha
```

### N1: 20150415

```
cd /data-pool/HalphaGroups/hdi/kpno2015/20140415
```

Note that junk files are already taken care of. There was an error in the junkfiles for this directory - a 0 replaced the o on 63, so this file was moved to junk manually and deleted from ORIGINALS. 

#### Pre-Checks on the Headers

```
gethead RASTRNG DECSTRNG FILTER1 FILTER2 EXPTIME OBJECT CMMTOBS c*fits
```
Note from 2016 reduction using iraf: darks had a -0.7 median value, but this was not corrected. Wondered if there was an overscan problem.

Ran trim as a test.  Now trying rest of the process, but crashed on the flat fielding part, complaining about an error with 'dtype'

Noticed that there are only 2 ha16 skyflats and no ha16 groups. Trying from scratch again, first removing all ha16 flat files. Crashes again. 

Rose tested under her installation with no problems. Maybe something wrong with the python setup/environment? Rose looked into this and set up a protocol to install at https://github.com/rfinn/HalphaImaging/wiki/02---Installation-notes. We discovered that there was still a conflict between photuils and the new conda version. Updating photutils to 1.3.0 fixed the problem.

Programs ran successfully. 

### N2: 20150416

Fixed junkfiles to remove 56 (test) and 57 (bad image) and moved those files to junk.

Headers look fine

Start run, but crash on bad CMMTOBS giving 'r' instead of 'R'. Used the following to fix 2 files (7129*16* and 17) : 

```
sethead c7129t0016f00.fits CMMTOBS='sky flat R'

```
Ran smoothly. Noticed that main directory has hzbtrc* fits files, while for the previous night, the hz* files are in the ZAPPED directory (because I ran the fixheader there). Leave this way for now.

### N3: 20150417

Headers look fine. Ran with no error messages!

### N4: 20150418

Headers look fine. Ran with no error messages! Note that MKW8 field has close to same seeing for all observations.

### N5: 20150419

Headers look fine. Ran with no error messages!

### N6: 20150420 (reduced 20240717)

Made junkfiles. In log, it is noted that NRGb004 exposures are "mostly bad data". Another note said "very windy". Headers fine, but crash during flat fielding shows cmmtobs set to lower-case r. Fixed that and rest of processing ran successfully.

### N7: 20150421

Made junkfiles. Some images had bad seeing/focus. Probably need to remove more of them upon examination. Headers fine. Processing routines ran with no problems.

### N8: 20150422

Made junkfiles. Some images had focus problems. Only one pair of HCG 079 and incomplete set of Abell 1367. Headers fine. Processing routines ran with no problems.

### Notes on targets for 2015a
* Standardized naming on files (GroupName-h0*)
* NRGs076-h01 extra dither to match to 2014
* 20150420 had a note that the NRGb004 fields were "mostly bad data"
* 20150421 files have to be vetted - not completely clear from log which files are worthless.
* HCG 79 and Abell 1367-h03 are incomplete.
* Dispose of files 76-80 from n6 hzdbtrc7133t0076o-78 - poor psf and note that data mostly bad

### Merging image from all nights of a run

```
cd /data-pool/HalphaGroups/hdi/kpno2014
mkdir allnights
cp 2015041?/hz*.fits allnights/.
```

Checked all headers and found two pointing images that strayed in from 20150419. Corrected junkfiles and removed those files from all directories. Moved all standard stars to a standards directory. Standardized group names.


### Create combined images:

### Run Source Extractor

```

```

This will produce the FWHMs for each set of images. Proceed with those that do not need further convolution. For those that do, need to decide if we want separate directory. cphead.py (see below) will also need fixing for g prefix. After convolution proceed with same steps below.

### Run Scamp
```
python ~/github/HalphaImaging/processHDI.py --uat --scamp
```

This will group fields according to the center. Review diagnostic plots to check that fields are identified properly. Look good for 2015 set. Still need to move in 2 extra dithers from 2016.

### Subtract median from images

```
python ~/github/HalphaImaging/processHDI.py --uat --submed -filestring hz
```

You need to then copy the scamp headers to they match the mh* prefix of the median-subtracted images so that swarp knows which header files to use. This script just copies all of the h*.head files to mh*.head. NOTE: this script needs to be edited to include the 'g' if you are using convolved images!

```
python ~/github/HalphaImaging/python3/cphead.py
```

### Run swarp to combine images:

*Be sure to use R-band as the refimage (The refimage is the reference image that the other filters should be centered on).

*get all lists of input R images into a list. For example:

```
ls *_Rm > swarp_input
```

* Make sure all of the files have images in them!

```
 wc -l *_Rm
```
* run processHDI.py with the swarp flag set

```
python ~/github/HalphaImaging/processHDI.py --uat --swarp --filelist swarp_input
```

* Check to see if swarp reports a reasonable saturation limit for each image.

```
gethead SATURATE *coadd.fits 
```

*If this is a problem, and it was for 2015, update the SATURATE keyword in the header as follows:

```
sethead *coadd.fits SATURATE='30000'
```

### Collect co-adds (for now, operating in same directory)


The following command will run getzp.py on each *coadd.fits image.
```
python ~/github/HalphaImaging/processHDI.py --uat --zp 
```
However this program needs adjustment for the HDI filters!


###TODO: 
* take care of issues with cphead.py, missing B filter, crashing getzp
* Did this: Move extra dithers from other nights into coadds. This should be done before running SE so that we take care of any convolution. 

## 2016a Data

Becky starts 20240715. 

* Following intructions on [processHDI page](https://github.com/rfinn/HalphaImaging/wiki/03---Using-processHDI.py) 
* starting with `kpno2016/20160409/`
 

### Move junk files
Becky has made a file in each directory that contains the list of bad/junk files, so run the following:

```
python ~/github/HalphaImaging/python3/uat_mvjunk.py --filename junkfiles
```


### N1: 20160409

Headers look fine. Ran

```
python ~/github/HalphaImaging/processHDI.py --uat --trim --bias --groupflat --flatwdome --zap --fixheader 
```
Crashed on some U flats (I think these were for a continuing project that we had to observe at some point). I moved those U files to junk and deleted the bias subtracted ones (unfortunately also deleted file 21, a shot of standard field RU149. I didn't replace it since we aren't using the standard fields anyway). 

Reran successfully.

### N2 and N3 had no usable observations

### N4: 20160412

* Edited junkfiles to include all sdss r files (dome flats, spectrophotometric standards), which were used for targeting of Greg Hallenbeck's Virgo dE galaxies and all U dome flat images.
* Changed CMMTOBS to 'R' for files c7491t0012o00.fits and c7491t0013o00.fits

Ran standard python command with no issues.

Comment: we may need to reset some of the galaxy field names. They are inconsistent! Also, there can be overlap of names of junkfiles and good images, especially for flat fields. This was true for some of the U dome files from the beginning of the night and sky flats that were carried out later in the night. Probably not a common issue, but it is worth checking.

### N5: 20160413

* Edited junkfiles for typo

Ran standard python command with no issues

### N6: 20160414

Headers fine

Ran standard python command with no issues

### Notes on targets for 2016a
* Standardized naming on files (GroupName-h0*)
* NRGb004-h01, NRGb161-h01, NRGb137-h01, WBL586-h01 extra dither to match to 2015

## Make combined images

## 2016b Data

Becky starts 20240715. 

* Following intructions on [processHDI page](https://github.com/rfinn/HalphaImaging/wiki/03---Using-processHDI.py) 
* starting with `kpno2016b/20161025/`
 

### Move junk files

* Becky has made a file in each directory that contains the list of bad/junk files, so run the following:

```
python ~/github/HalphaImaging/python3/uat_mvjunk.py --filename junkfiles
```

### N1: 20161025
* Checked junkfiles: Fixed typo (0 instead of o) for file 52

Headers use nonstandard capital 'H' for the filter name, plus the central wavelength. We'll see if this runs....

```
python ~/github/HalphaImaging/processHDI.py --uat --trim --bias --groupflat --flatwdome --zap --fixheader 
```

Runs successfully! (What a program!)

### N2: 20161026
* removed V and I flats (for another program) using junkfiles

Headers look fine. Ran with no problems. 

### N3: 20161027 (Becky starts 202407158). 
* Note that clouds were an intermittent problem. Some images (31 and 32, for example) are noted as being faint. Including all for now.

Headers look fine. Ran with no problems. 

### N4: 20161028

Headers look fine. Ran with no problems. 

### N5: 20161029
* R dome flats showed some inconsistency, according to log. Apparently stair lights were on for part of the time. Removed the ones that appeared to be affected, but took best guess since the log was not clear. (edited junkfiles from original)
* WBL085 fields mislabeled as SRGb085! Fixed in processed images.

Headers look fine. Ran with no problems.

Run notes:
* may have to remove some images that are faint due to clouds
* some of the fields have extra exposures in 2017 - see note below.

## 2017a Data

Becky starts 20240718

* Following intructions on [processHDI page](https://github.com/rfinn/HalphaImaging/wiki/03---Using-processHDI.py) 
* starting with `kpno2017/20171017/`
 

### Move junk files
* Becky has made a file in each directory that contains the list of bad/junk files, so run the following:

```
python ~/github/HalphaImaging/python3/uat_mvjunk.py --filename junkfiles
```


### N1: 20171017
* socket server gone at image 44: RA and Dec missing
* closed early due to clouds.

Headers look ok (except image 44). However SDSS r domes are labelled 'r', which conflicts with R. Since no SDSS r exposures, those files are moved to junk. Ran successfully.

### N2: 20171018
* updated junkfiles to include SDSS r filter flats, since not used. Also caught some errors. 
* closed most of second half of night due to clouds

Headers ok, program ran successfully

### N3: 20171019  (Becky starts 20240723)
* Some clouds around, some trouble with focus. Dome closed part of night.
* updated junkfiles:
* removed SDSSr dome and sky flats since SDSS r not used in observations (and header names would need correcting)
* file 30 is marked as having noise, probably cut; leaving for now.

Headers ok, program ran successfully

### N4: 20171020
* Updated junkfiles: fixed typo, removed SDSSr flats
* Not a good night - dome closed part of night, noise issues

Headers ok, program ran successfully

### N5: 20171021
* intermittent noise, file 46, 79, 103, 115 have noise in log, but leaving in because long Halpha images.
* SRGB063-h01 phot calib files 102-103, but noise in 103! These were repeated N6; leaving in for now.
* SRGb149-h01 phot cal 127-128
* updated SDSS dome flat comments to be the same as the object files (SDSS r rather than SDSSr)

Headers otherwise ok, program ran successfully

### N6: 20171022
* CCD noise problems during biases and flats, but did repeat observations at telescope to get enough good files
* Junkfiles: no changes

Headers ok, program ran successfully

Run notes:
* intermittent noise in camera; may affect some files, especially Halpha; see notes above
* 20171017: one image missing RA and Dec. Need to add approximate value.

## 2018a Data

Becky starts 20240723

* Following intructions on [processHDI page](https://github.com/rfinn/HalphaImaging/wiki/03---Using-processHDI.py) 
* starting with `kpno2018/20181101/`
 

### Move junk files
* Checked junkfiles
* Becky has made a file in each directory that contains the list of bad/junk files, so run the following:

```
python ~/github/HalphaImaging/python3/uat_mvjunk.py --filename junkfiles
```

### N1: 20181101 
* some clouds at beginning

Headers ok, program ran successfully

### N2: 20181102
* noise in some of the dome flats
* biases were repeated after problem with dome flats, but chose to use the initial ones, since mean seemed similar and some of the newer ones had noise problem.
* updated junkfiles
* Files 62 and 63 lost telemetry!

Headers ok, program ran successfully


### N3: 20181103 (Becky starts 20240724)
* junkfiles ok

Headers ok, program ran successfully

### N4: 20181104 
* junkfiles updated
* BVR images of Dumbbell Nebula - leaving in for now.

Headers ok, program ran successfully

### N5: 20181105
* noise in biases in early part of night, but repeated with no problems. Leaving in an extra 5 before sky flats that were also good.
* updated junkfilies
* includes several "photcal": SRGb026, SRGb078, SRGb079, SRGb074, SRGb158, PPS098, SRGs148, WBL142, NRGb025 (plus extra dither)

Headers ok, program ran successfully


Run notes:
* some intermittent noise problems, especially in the bias observations

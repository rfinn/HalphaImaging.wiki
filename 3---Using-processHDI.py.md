## update HalphaImaging repository ##

```
cd ~/github/HalphaImaging
git pull
```

or clone the directory if you don't already have it

```
cd ~/github

git clone https://github.com/rfinn/HalphaImaging.git
```

## make a list of junk files ##

This could be pointing check, saturated sky flats, tracking problem, etc.

Create a file that has:
- a prefix (o, b, f for object, bias, flat)
- followed by a 4-digit number that identifies the file

```

```



## move junk files ##

```

python ~/github/HalphaImaging/uat_mvjunk.py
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
processHDI.py --trim --zap --groupflat --flatwdome --fixheader 
```

## Move all files from a run to one directory ##

For example
```
mkdir virgo-allfiles-2017
mv 20170519/hd*.fits virgo-allfiles-2017
mv 20170520/hd*.fits virgo-allfiles-2017
...
```

## Run Source Extractor, Scamp, and Group Files ##

```
cd virgo-allfiles-2017
python ~/github/HalphaImaging/processHDI.py --astr
```
### Need to do some checking here.  

Make sure you haven't included any bad files accidentally.  gethead is useful here.  For example:

```
gethead FILTER h*o00.fits
```
This let me pull out a few images taken in the V band filter - don't really care about these.
```
gethead OBJECT h*o00.fits
```
make sure everything is named correctly.

```
gethead EXPTIME h*o00.fits
```
- no anamolously short exposure times

### Review Diagnostic Plots
```
cp *.png ~/research/Halpha/temp/.
cp *.xml ~/research/Halpha/temp
```
- then I scp them to my mac (can't scp directly from /mnt/qnap_home for some reason...)
- open xml file in topcat - lots of info here

## Run Swarp to combine the images ##
Be sure to use R-band as the refimage (The refimage is the reference image that the other filters should be centered on).

get all lists of input R images into a list

```
ls pointing*_R > swarp_input

```
Make sure all of the files have images in them!
```
 wc -l pointing*_R
```
Then run processHDI.py with the swarp flag set

```
python ~/github/HalphaImaging/processHDI.py --swarp --filelist swarp_input
```

## Solve for Flux Zeropoint for each coadd ##
```
getzp.py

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


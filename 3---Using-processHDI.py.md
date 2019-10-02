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

## Run Swarp to combine the images ##
Be sure to use R-band as the refimage (The refimage is the reference image that the other filters should be centered on).

uat_astr_mosaic.py --swarp --l pointing-1_R 
This creates pointing-1_R.coadd.fits

uat_astr_mosaic.py --swarp --l pointing-1_ha4 --refimage pointing-1_R.coadd.fits
uat_astr_mosaic.py --swarp --l pointing-1_R --refimage pointing-1_R.coadd.fits
Before proceeding, it is beneficial to open each coadd.fits in ds9 so that you can blink between all the filters and make sure they are aligned with one another. Z-scale is quickest.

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


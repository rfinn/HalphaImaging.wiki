## Welcome to the Halpha Imaging wiki!

This repository houses the code that we use to reduce H-alpha imaging data that was taken with the Mosaic and HDI cameras at the KPNO 0.9-m telescope.

This page give the programs in the order they are used, with a VERY brief description on how to use them.  See the [Data Reduction Guide](https://github.com/rfinn/HalphaImaging/wiki/Data-Reduction-Guide) for details on how to use these programs.

## Requirements
* python 2.7
* astropy
* ccdproc
* sextractor
* scamp
* swarp

## Reducing CCD Data
0. **uat_myjunk.py** <p> This program will move junk files (focus, test, bad images, etc) to a subdirectory called junk.  You must create a file called junkfiles that lists the image numbers to move.  You can use 0001-0010 to get rid of 1 through 10.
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
```
1. **uat_overscantrim.py** <p> Subtract overscan region and trim images.
```
usage: uat_HDIoverscantrim.py [-h] [--filestring FILESTRING]
                              [--irafbiassec IRAFBIASSEC]
                              [--iraftrimsec IRAFTRIMSEC]

Subtract overscan bias and trim images.

optional arguments:
  -h, --help            show this help message and exit
  --filestring FILESTRING
                        string to use to get input files (default = "c", which
                        grabs all of the files "c*o00.fits")
  --irafbiassec IRAFBIASSEC
                        biassec in iraf notation. default is [4100:4150,
                        1:4150], which applies to HDI camera
  --iraftrimsec IRAFTRIMSEC
                        biassec in iraf notation. default is [4100:4150,
                        1:4150], which applies to HDI camera
```
2. **uat_zapcosmicrays.py** <p> Removes cosmic rays from files that match the input string.  This takes 20-25 sec per image, so I suggest running on the object images only (tr*o00.fits) and not on the bias and flat images.  This will take a few minutes, so you have time to get a cup of coffee.

```
usage: uat_zapcosmicrays.py [-h] [--filestring FILESTRING] [--gain GAIN]
                            [--rdnoise RDNOISE]

Remove cosmic rays using LAcosmic

optional arguments:
  -h, --help            show this help message and exit
  --filestring FILESTRING
                        match string for input files (default = tr*o00, which
                        gets tr*o00*.fits)
  --gain GAIN           gain in e-/ADU. default is 1.3, which applies to HDI
                        camera
  --rdnoise RDNOISE     gain in e-/ADU. default is 1.3, which applies to HDI
                        camera
```
3. **uat_HDIgroupflatfiles.py** <p>
This program combines and normalizes flats of the same filter.  If you only run zapcosmicrays on the object images, then run with the following command:
```
python ~/github/HalphaImaging/uat_HDIgroupflatfiles.py --filestring tr
```
Otherwise, the defaults should be fine.
```
usage: uat_HDIgroupflatfiles.py [-h] [--filestring FILESTRING]

Groups images by filter and creates flatfield images

optional arguments:
  -h, --help            show this help message and exit
  --filestring FILESTRING
                        match string for input files (default = ztr, which
                        gets ztr*.fits)

```
4. **uat_HDIflattenwithdome.py** <p> 
This code divides the image by the normalized flat to create a flattened image. Prepends a 'd' to the input image name.

```
usage: uat_HDIflattenwithdome.py [-h] [--filestring FILESTRING]

Flatten images with dome flat taken in corresponding filter

optional arguments:
  -h, --help            show this help message and exit
  --filestring FILESTRING
                        match string for input files (default = ztr, which
                        gets ztr*.fits)

```
5. **uat_HDIflattenwithsky.py** <p>
This code divides the image by the normalized sky flat that was taken in the same filter.  If you have flattened with the dome flats, use the following command:
6. **uat_mvshortexptime.py** <p> 
This program moves test images to a subdirectory titled short_exptime. Images with an exposure time under 61 seconds were added to that subdirectory.
```
uat_mvshortexptime.py --filestring d
```
```
usage: uat_mvshortexptime.py [-h] [--filestring FILESTRING]
                             [--minexptime MINEXPTIME] [--subdir SUBDIR]

Move images with short exposure times to a subdirectory

optional arguments:
  -h, --help            show this help message and exit
  --filestring FILESTRING
                        match string for input files (default = ftr, which
                        looks for ftr*.fits files)
  --minexptime MINEXPTIME
                        min exposure time of science frames (default = 61 sec)
  --subdir SUBDIR       subdirectory for short exptime images (default =
                        short_exptime)
```
7. **uat_HDIfixheader.py**<p>
This program changes the headers of each .fits file so we can use the new files as inputs for programs like Scamp & Swarp that required different header fields. These new headers include basic WCS information. We also translate non-standard header keywords into more standard names (EX: CMMTOBS --> FILTER).  Default pixel scale is set for HDI.

```
usage: uat_HDIfixheader.py [-h] [--filestring FILESTRING]
                           [--pixscalex PIXELSCALEX] [--pixscaley PIXELSCALEY]

Edit image headers to include basic WCS information to the HDI image headers

optional arguments:
  -h, --help            show this help message and exit
  --filestring FILESTRING
                        match string for input files (default = d, which
                        operates on all d*.fits files)
  --pixscalex PIXELSCALEX
                        pixel scale in x (default = 0.00011808)
  --pixscaley PIXELSCALEY
                        pixel scale in y (default = 0.00011808)
```

## Make Image Mosaics

**uat_astr_mosaic.py** creates the image mosaics.
This program is run in three steps:  
* run sextractor to create object lists
* run scamp to solve WCS and photometric zeropoints
* run swarp to make the mosaics

```
usage: uat_astr_mosaic.py [-h] [--filestring FILESTRING] [--s] [--scamp]
                          [--swarp] [--l L] [--d D] [--refimage REFIMAGE]
                          [--m]

Run sextractor, scamp, and swarp to determine WCS solution and make mosaics

optional arguments:
  -h, --help            show this help message and exit
  --filestring FILESTRING
                        string to use to get input files (default = "h", which
                        grabs all of the files "h*o00.fits")
  --s                   Run sextractor to create object catalogs
  --scamp               Run scamp
  --swarp               Run swarp to create mosaics
  --l L                 List of images to input to swarp
  --d D                 Locates path of default config files. Default is
                        ~/github/HalphaImaging/astromatic
  --refimage REFIMAGE   use a reference image to set center and size of output
                        mosaic
  --m                   set if running for mosaic data

```

1. Run sextractor on images to create object lists.

```
python ~/github/HalphaImaging/uat_astr_mosaic.py --s --filestring 'h'
```

2. Run scamp to solve the WCS.  Scamp compares the positions of detected sources and compares them to a reference catalogue.  By comparing to the reference catalogs, Scamp is able to identify coordinates for each object in the image and determine the astrometric solution.  The program as configured uses SDSS-DR7 as the reference catalog.  

```
python ~/github/HalphaImaging/uat_astr_mosaic.py --scamp --filestring 'h'

```
Lots of good information is contained in scamp.xml.  Open this with safari on the mac, or with another web browser on linux.  It didn't seem to open correctly on my mac with chrome, for what it's worth.

3. Group objects by pointing and filter.  We will use these to feed into swarp.

```
uat_HDIsortobjects.py --filestring h
```

4. Run swarp on one object, one filter at a time.

Here is the recommended sequence.  First, create the R-band mosaic:
```
python ~/github/HalphaImaging/uat_astr_mosaic.py --swarp --l MKW8_R
```
This creates MKW8_R.coadd.fits and MKW8_R.coadd.weight.fits.

Now combine the H-alpha images, using the R-band coadd image as a reference so that the R and and H-alpha images are perfectly aligned.
```
python ~/github/HalphaImaging/uat_astr_mosaic.py --swarp --l MKW8_ha16 --refimage MKW8_R.coadd.fits
```

Finally, remake the R-band image, using the R-band coadd as the reference image (I know, this should be necessary, but it is).
```
python ~/github/HalphaImaging/uat_astr_mosaic.py --swarp --l MKW8_R --refimage MKW8_R.coadd.fits
```

Open your R and Halpha images in ds9, blink, and enjoy the fruits of your labor.

## Flux Calibration of Coadded Images

1. **getzp.py**

This will run source extractor, download a catalog from PAN-STARRS, match sources and solve for the photometric zeropoint in AB magnitudes.  The zeropoint is written to the image header as PHOTZP (also adds PHOTSYS=AB and FLUXZPJY = 3631)
```
usage: getzp.py [-h] [--image IMAGE] [--instrument INSTRUMENT]
                [--filter FILTER] [--nexptime] [--naper NAPER]
                [--nsigma NSIGMA] [--d D]

Run sextractor, get Pan-STARRS catalog, and then computer photometric ZP
 
 from within ipython: 
 %run ~/github/Virgo/programs/getzp.py --image pointing031-r.coadd.fits --instrument i 

 then:
 x,y = fitzp() 
 
 The y intercept is -1*ZP. 
 
 x and y data are returned in case you want to make additional plots.

optional arguments:
  -h, --help            show this help message and exit
  --image IMAGE         Image for ZP calibration
  --instrument INSTRUMENT
                        HDI = h, KPNO mosaic = m, INT = i
  --filter FILTER       filter (R or r; use r for Halpha)
  --nexptime            set this flag if the image is in ADU rather than ADU/s
  --naper NAPER         select fixed aperture magnitude.  0=3pix; 1=5pix; 2=7pix
  --nsigma NSIGMA       number of std to use in iterative rejection of ZP fitting.  default is 2.5
  --d D                 Locates path of default config files.  Default is ~/github/HalphaImaging/astromatic

```



## Determine Filter Ratio and Subtract Mosaics

1. **uat_sextractor_2image.py**

```
usage: uat_sextractor_2image.py [-h] [--d D] [--image1 IMAGE1]
                                [--image2 IMAGE2] [--plot]
                                [--imagedir IMAGEDIR]

Run sextractor in two-image mode. To run from within ipython: %run
~/github/HalphaImaging/uat_sextractor_2image.py --image1 pointing-
1_R.coadd.fits --image2 pointing-1_ha4.coadd.fits --plot --imagedir './'

optional arguments:
  -h, --help           show this help message and exit
  --d D                Locates path of default config files
  --image1 IMAGE1      image used to define apertures (R-band)
  --image2 IMAGE2      image used to for measuring phot based on image1
                       (typically this is the Halpha image)
  --plot               make diagnostic plots
  --imagedir IMAGEDIR  directory for saving plots
```

Make a subdirectory called plots.  Then run:
```
python ~/github/HalphaImaging/uat_sextractor_2image.py --image1 MKW8_R.coadd.fits --image2 MKW8_ha16.coadd.fits --plot --imagedir 'plots/'
```

2. **uat_subtract_continuum.py**  Subtract the image mosaics, mostly just for fun, but also to look for H-alpha dots.
```
usage: uat_subtract_continuum.py [-h] [--pointing POINTING] [--id ID] [--r R]
                                 [--ha HA] [--scale SCALE] [--mosaic]

This program subtracts scaled R-band image from Halpha.
 
To subtract mosaics:
~/github/HalphaImaging/uat_subtract_continuum.py --r A1367-h02_R.coadd.fits --ha A1367-h02_ha12.coadd.fits --scale 0.0445 --mosaic 

To subtract cutouts:
~/github/HalphaImaging/uat_subtract_continuum.py --cluster A1367 --scale 0.044 --id 113364

optional arguments:
  -h, --help           show this help message and exit
  --pointing POINTING  Cluster prefix of image for continuum subtraction. Use
                       this if you are subtracting continuum from a cutout
                       rather than a mosaic.
  --id ID              NSAID of image for continuum subtraction. Use this if
                       you are subtracting continuum from a cutout rather than
                       a mosaic.
  --r R                R-band image. Use this if you are subtracting mosaic
                       images rather than cutouts.
  --ha HA              Halpha image. Use this if you are subtracting mosaic
                       images rather than cutouts.
  --scale SCALE        factor to scale R-band image by before subtracting from
                       Halpha image
  --mosaic             set this if subtracting mosaic images rather than
                       cutouts. It will make the figure bigger so you can see
                       the mosaics better.
```

As an example:

```
python ~/github/HalphaImaging/uat_subtract_continuum.py --r MKW8_R.coadd.fits --ha MKW8_ha16.coadd.fits --scale 0.0422 --mosaic
```

## Creating Cutouts

1. uat_convolve_images.py - under development

2.  **uat_make_cutouts.py** - creates postage-stamp cutouts of galaxies within the FOV of the mosaic image and with a recession velocity that would allow H-alpha to be detected by the specified H-alpha filter.
```
usage: uat_make_cutouts.py [-h] [--image IMAGE] [--catalog CATALOG]
                           [--Haimage HAIMAGE] [--filter FILTER]
                           [--nhalpha NHALPHA] [--Rscale SCALE]
                           [--prefix PREFIX] [--plot]

Get cutouts for NSA galaxies within field of view of mosaic and redshift range
of designated H-alpha filter

optional arguments:
  -h, --help         show this help message and exit
  --image IMAGE      mosaic/HDI image to make cutouts from
  --catalog CATALOG  full path to the NSA catalog
  --Haimage HAIMAGE  H-alpha HDI/mosaic image to make cutouts from
  --filter FILTER    Filter for the input mosaic image (e.g. r, R, Ha).
                     Default value is R.
  --nhalpha NHALPHA  H-alpha filter number (e.g. 4, 8, 12 or 16). Default
                     value is 12.
  --Rscale SCALE     cutout size = (scale x Re, scale x Re) - increase scale
                     to increase size of cutout. Default value is 15.
  --prefix PREFIX    cluster name to preprend to cutout image names (no
                     spaces!). Default value is A1367.
  --plot             plot cutouts and position wrt mosaic. Default value is
                     False.
```
As an example:

```
~/github/HalphaImaging/uat_make_cutouts.py --image sci_N5375_ha_v2.coadd-sky.fits --catalog ~/github/Virgo/tables/nsa.virgo.fits  --nhalpha 4 --prefix N5375 --Rscale 6 --filter ha
```

3. **uat_mask.py**

```
usage: uat_mask.py [-h] [--R-image IMAGE] [--Ha-image HAIMAGE] [--path PATH]
                   [--nods9] [--param PARAM] [--threshold THRESHOLD]
                   [--snr SNR] [--cmap CMAP]
Create a mask for extraneous objects in field

optional arguments:
  -h, --help            show this help message and exit
  --R-image IMAGE       R-band image to mask
  --Ha-image HAIMAGE    Halpha image to mask to use as a comparison when
                        identifying stars
  --path PATH           Locates path of default config files. Default is
                        ~/github/HalphaImaging/astromatic
  --nods9               Set this if you DO NOT want to use ds9 to display mask
  --param PARAM         sextractor parameter file. Default is
                        default.sex.HDI.mask
  --threshold THRESHOLD
                        sextractor DEBLEND_MINCONT: 0=lots of deblending;
                        1=none (default = .005)
  --snr SNR             snr to use for sextractor detections (default is 2).
  --cmap CMAP           color map to use when displaying image mask. default
                        is gist_heat_r.
```
4. **fluxcal2header.py**

This program calcuates the conversion from image units (presumably ADU/s) to flux density (Fnu), flux (nuFnu), luminosity (nuLnu), and SFR (Msun/yr) for Halpha images.

If the images already have the required keywords in their headers, then you just need to run

```
%run ~/github/HalphaImaging/fluxcal2header.py --image NRGs27-110287-R.fits
```
The program has optional flags that allow users to provide the required information at the command line if the image doesn't have the required keywords.

```
usage: fluxcal2header.py [-h] [--image IMAGE] [--filter FILTER] [--ZP ZP]
                         [--redshift REDSHIFT]
                         [--redshift_keyword REDSHIFT_KEYWORD]

Calculate conversion from ADU/s to flux density, flux and SFR (if Halpha
filter). The program will read info from the image header (header keywords =
FILTER, PHOTZP, REDSHIFT, ZDIST). The user has the option to provide the
required information (filter, ZP, redshift) at the command line.

optional arguments:
  -h, --help            show this help message and exit
  --image IMAGE         input image
  --filter FILTER       Image filter. Options are: R, r, ha, ha4, ha8, ha12,
                        ha16
  --ZP ZP               flux zeropoint in AB system
  --redshift REDSHIFT   galaxy redshift - required to add luminosity (and SFR
                        if H-alpha filter) conversion to image header.
  --redshift_keyword REDSHIFT_KEYWORD
                        header keyword for redshift. Usually this is either
                        REDSHIFT or ZDIST.

```
5.  uat_setxtractor_2image.py

```

python ~/github/HalphaImaging/uat_sextractor_2image.py --image1 NRGs27-157146-R.fits --image2 NRGs27-157146-CS.fits


usage: uat_sextractor_2image.py [-h] [--d D] [--image1 IMAGE1]
                                [--image2 IMAGE2] [--plot]
                                [--imagedir IMAGEDIR]

Run sextractor in two-image mode. To run from within ipython: %run
~/github/HalphaImaging/uat_sextractor_2image.py --image1 pointing-
1_R.coadd.fits --image2 pointing-1_ha4.coadd.fits --plot --imagedir './'

optional arguments:
  -h, --help           show this help message and exit
  --d D                Locates path of default config files
  --image1 IMAGE1      image used to define apertures (R-band)
  --image2 IMAGE2      image used to for measuring phot based on image1
                       (typically this is the Halpha image)
  --plot               make diagnostic plots
  --imagedir IMAGEDIR  directory for saving plots


```
6.  uat_subtract_continuum.py
>     usage: uat_subtract_continuum.py [-h] [--cluster CLUSTER] [--id ID] [--r R]
>                                      [--ha HA] [--scale SCALE] [--mosaic]
>     This program subtracts scaled R-band image from Halpha.
>  
>     To subtract mosaics:
>     ~/github/HalphaImaging/uat_subtract_continuum.py --r A1367-h02_R.coadd.fits --ha A1367-h02_ha12.coadd.fits --scale 0.0445 --mosaic 
>     To subtract cutouts:
>     ~/github/HalphaImaging/uat_subtract_continuum.py --cluster A1367 --scale 0.044 --id 113364

>     optional arguments:
>       -h, --help         show this help message and exit
>       --cluster CLUSTER  Cluster prefix of image for continuum subtraction. Use
>                          this if you are subtracting continuum from a cutout
>                          rather than a mosaic.
>       --id ID            NSAID of image for continuum subtraction. Use this if you
>                          are subtracting continuum from a cutout rather than a
>                          mosaic.
>       --r R              R-band image. Use this if you are subtracting mosaic
>                          images rather than cutouts.
>       --ha HA            Halpha image. Use this if you are subtracting mosaic
>                          images rather than cutouts.
>       --scale SCALE      factor to scale R-band image by before subtracting from
>                          Halpha image
>       --mosaic           set this if subtracting mosaic images rather than
>                          cutouts. It will make the figure bigger so you can see
>                          the mosaics better.

## Plotting radial profiles

1. **uat_measure_ellip_phot.py**
```
usage: uat_measure_ellip_phot.py [-h] [--pointing POINTING] [--id ID]
                                 [--mask MASK] [--imagepath IMAGEPATH]
                                 [--rmax RMAX] [--naper NAPER] [--plot]
                                 [--verbose]

This code takes an image, and a SExtractor catalog.

optional arguments:
  -h, --help            show this help message and exit
  --pointing POINTING   Cluster prefix of image for continuum subtraction. Use
                        this if you are subtracting continuum from a cutout
                        rather than a mosaic.
  --id ID               NSAID of image for continuum subtraction. Use this if
                        you are subtracting continuum from a cutout rather
                        than a mosaic.
  --mask MASK           mask to use when measuring photometry
  --imagepath IMAGEPATH
                        path to image. default is current directory
  --rmax RMAX           maximum radius to measure photometry out to. This is a
                        multiple of what sextractor measures as R90 for r-band
                        image. Default is 2xR90.
  --naper NAPER         Number of apertures to use. Default is 20.
  --plot                generate plot of enclosed flux vs radius using
                        matplotlib. default is False.
  --verbose             print statements to monitor progress of code

```

## Work in progress
* uat_read_cats.py


## Not Used 

* uat_reduceHDI.py

* uat_review_contsub.py

* uat_rungalfit.py


## Requirements

The reduction process relies on astropy.
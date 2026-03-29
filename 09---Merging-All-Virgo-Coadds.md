## Overview

Prior to ingesting MOSAIC imaging, we have 215 r/R pointings

| Telescope | Filter | Nimage | N 2026 |
|----|----|---|--|
| HDI | R | 20 | 18 |
| HDI | r| 12 | 14 |
| HDI | ha4 | 32 | 32 |
| INT | r | 117 | 123 |
| INT | r-shifted | 116 ** |NA |
| INT | Halpha | 107*** |113 |
| INT |  Ha6657 |11*** |10 |
| BOK | r| 66 | 66|
| BOK | Ha4 | 66 | 66|



| TODO: Need to check on this INT pointings.  |
| --- |

  
## Create a directory containing all of the coadds
> [!NOTE]
> 2025/2026 rebuild of coadds are stored in `/data-pool/Halpha/coadds-2025DEC/`

On draco, I am copying all of the coadds to the all-virgo-coadds directory, rather than creating symbolic links.


from `(base) rfinn@virgof:/media/rfinn/hdata/coadds/all-virgo-coadds `

```
cp ../virgo-coadds-INT-2022/*.fits .
cp ../virgo-coadds-INT-2019-Jun/*.fits .
cp ../virgo-coadds-INT-2019-Feb/*.fits .
cp ../virgo-coadds-HDI/*.fits .
cp ../virgo-coadds-BOK-all/*.fits .
```


## Build PSF images

```
cd /data-pool/Halpha/psf-images
python ~/github/halphagui/batch_buildpsf.py --coaddir /media/rfinn/hdata/coadds/virgo-coadds-INT-2019-Feb/ --int 
python ~/github/halphagui/batch_buildpsf.py --coaddir /media/rfinn/hdata/coadds/virgo-coadds-INT-2019-Jun/ --int
python ~/github/halphagui/batch_buildpsf.py --coaddir /data-pool/Halpha/coadds/virgo-coadds-BOK-all/ --bok
```

When rebuilding the BOK coadds for a second time, I copied the coadds right to the 
```
/data-pool/Halpha/all-virgo-coadds/ 
```
directory, so the correct command is 
```
python ~/github/halphagui/batch_buildpsf.py --coaddir /data-pool/Halpha/coadds/all-virgo-coadds/ --bok
```

### Run buildpsf.py on one image
move to psf dir
```
cd /data-pool/Halpha/psf-images
```
Run program on one image, but be sure to give the full path
```
python ~/github/halphagui/buildpsf.py --image /data-pool/Halpha/coadds/all-virgo-coadds/VF-246.890+21.523-BOK-20220426-VFID3598-Ha4.fits --bok

```

| TODONE: Rebuilding PSF images failed on BOK the second time through.  Need to figure out why.   Answer: I wasn't using the weight images, so it was getting bogged down in finding sources near the edges or in zero exposure areas. |
| --- |


## Run getzp for all galaxies

> [!NOTE]
> When trying to run getzp.py on Bok images in parallel, 3 images got corrupted.  This might be due to the part where the code normalizes each quadrant in the image.  I replace the images from the external drive 

Get the list of coadd names.  
On draco, run:
```
cd /media/rfinn/hdata/coadds/all-virgo-coadds/
python ~/github/Virgo/programs/get_coadd_names.py
```
This creates the list of local path names of the r-band images in `virgo-coadds.csv', and this can be used as the input filelist for `gnu parallel`.
This also creates the list of local path names of the halpha images in `virgo-coadds-ha.csv', and this can be used as the input filelist for `gnu parallel`.


Remove any existing cat files that are in the directory (note: these should be moved to either `SEcats_filterratio` or `SEcats_getzp` after running that step).


```
rm SEcats_getzp/VF*.cat
```

Run `batch_getzp.py` in parallel to run `getzp.py` on all of the coadds.

First, start with a test sample:
```
parallel --bar -j 20 --memfree 60G --joblog getzp.joblog --results getzp_logs  python ~/github/HalphaImaging/python3/batch_getzp.py "{}" :::: virgo-coadds-test.csv 
```

```
parallel --bar -j 20 --memfree 60G --joblog getzp.joblog --results getzp_logs  python ~/github/HalphaImaging/python3/batch_getzp.py :::: virgo-coadds-ha-test.csv 
```

If that works ok, then run on the full sample:
```
cd /data-pool/Halpha/coadds/all-virgo-coadds/
parallel --bar --j 20 --memfree 60G --joblog getzp.joblog --results getzp_logs  python ~/github/HalphaImaging/python3/batch_getzp.py :::: virgo-coadds.csv 
```

Timing information for r-band images:
```
ETA: 0s Left: 0 AVG: 3.78s  local:0/225/100%/3.8s 
```

Run on full list of halpha images:
```
cd /data-pool/Halpha/coadds/all-virgo-coadds/
parallel --bar -j 20 --memfree 60G --joblog getzp.joblog --results getzp_logs  python ~/github/HalphaImaging/python3/batch_getzp.py :::: virgo-coadds-ha.csv 
```



To run on BOK images only (like after I rebuilt the coadds a second time...)
```
cd /media/rfinn/hdata/coadds/all-virgo-coadds/
python ~/github/Virgo/programs/get_coadd_names.py --bokonly
parallel --bar -j 16 --memfree 60G --joblog getzp_BOK.joblog --results getzp_logs python ~/github/havirgo/python/rebatch_getzp.py :::: virgo-bok-coadds.csv 
```


I then move all SE catalogs (451 in total) to a subdirectory.  These are the catalogs run on each image, but to measure the filter ratio, SE is run in two-image mode.

```
mv *.cat SEcats_getzp/.
```

## Add Halpha Imaging to R-band Image Header

For 2025 Coadds:
```
cd /data-pool/Halpha/coadds-2025DEC
python ~/github/HalphaImaging/python3/uat_add_haimage_to_rheader.py --filestring VF --vfs
```

## Get Filter Ratios

> [!NOTE]
> If the SE catalogs from getzp are still in the directory, filterratio will try to use those and the program will fail.


Get filter ratio, and save plot in `plots-filterratio/` subdirectory.

*As of 2024-05-22, we have 225 coadds.*

### Testing on One Image

```
python ~/github/halphagui/batch_filterratio.py --oneimage VF-126.626+28.211-BOK-20210417-VFID3106-r.fits
```

### Run using gnu parallel

```
parallel --bar -j 16 --memfree 60G --joblog batch_filterratio.joblog --results batch_filterratio_logs python ~/github/halphagui/batch_filterratio.py --oneimage :::: virgo-coadds.csv
```

### Results 2025 Rebuild
Last one took a LONG time...
```
ETA: 2s Left: 1 AVG: 2.95s  local:1/227/100%/3.0s 
```

Ending timing:
```
ETA: 0s Left: 0 AVG: 3.99s  local:0/228/100%/4.0s 
```



### Prior Results
Results 2024-05-22: got 225 plots in the `plots-filterratio` directory.  So all images are accounted for!


2024-05-27: rerunning after fixing some issues with BOK images, and it seems to be running slow!  Oh wait, a bunch just finished, so maybe it's ok.  I will record time here for future reference.

```
ETA: 318s Left: 43 AVG: 7.48s  local:43/23/100%/8.7s 
```

### If you want to run in slow motion
Run from the directory with the coadds /data-pool/Halpha/coadds/all-virgo-coadds
```
python ~/github/halphagui/batch_filterratio.py
```
You can edit ```inames``` at the beginning to run just on BOK images, for example.  

Results: got 211 figures in the plots-filterratio directory.  So the process failed for 4 image pairs.


### Getting Filter Ratio and Create CS images for one Image
Run from the directory with the coadds /data-pool/Halpha/coadds/all-virgo-coadds
```
python ~/github/halphagui/batch_filterratio.py --oneimage VF-172.650+35.671-BOK-20210417-VFID2484-r.fits
```

*Keeping notes below.  Some of the issues were due to different size in halpha and r-band images.  Fixed this in `INT_align_images.py`.*
| TODONE: Need to find ~~4~~ 2 images for which filter ratio code failed.  |
| --- |
* 2 were BOK images where the r-band and Halpha images were taken on different dates.
* need to locate the second 2 ~~4~~

## Build Web Pages
### Get a list of the coadded images

```
cd /data-pool/Halpha/coadds/all-virgo-coadds
python ~/github/Virgo/programs/get_coadd_names.py 
python ~/github/Virgo/programs/get_coadd_names.py --bokonly
```

Then move text files to `html_dev` directory

```
cp virgo*fullpath.txt /data-pool/Halpha/html_dev/.
```
### Build All Pages


> [!NOTE]
> When rebuilding coadds in Dec 2025 - Feb 2026, I first moved previous version of `html-dev` to `html-dev-pre2025`.  Building 
> new version of web pages in `html-dev`.

From html directory (```/data-pool/Halpha/html-dev/```), run the following:

```
python ~/github/havirgo/python/build_web_coadds2.py 

```

To build one page:
```
python ~/github/havirgo/python/build_web_coadds2.py --coaddir /data-pool/Halpha/coadds-2025DEC/ --psfdir /data-pool/Halpha/psf-images/ --oneimage /data-pool/Halpha/coadds-2025DEC/VF-118.185+20.985-INT-20190205-p001-r.fits
```

To build all the pages in parallel:
```
parallel --bar -j 20 --memfree 60G --joblog build_web_coadds.joblog --results build_web_coadds_logs python ~/github/havirgo/python/build_web_coadds2.py --coaddir /data-pool/Halpha/coadds-2025DEC/ --psfdir /data-pool/Halpha/psf-images/ --oneimage :::: virgo-coadds-fullpath.txt
```

Timing information for running full sample in parallel:
```
ETA: 0s Left: 0 AVG: 5.16s  local:0/227/100%/5.2s
```

### Build BOK Pages only
I remade the bok coadds and so just want to rebuild their pages:

From html directory (```/data-pool/Halpha/html-dev/```), run the following:
```
parallel --bar -j 20 --memfree 60G --joblog build_web_coadds.joblog --results build_web_coadds_logs python ~/github/Virgo/programs/build_web_coadds2.py --oneimage :::: virgo-bok-coadds-fullpath.txt
```

Timing information:
```
ETA: 0s Left: 0 AVG: 0.33s  local:0/66/100%/0.5s
```
The following is w/out using gnu parallel:
```
python ~/github/Virgo/programs/build_web_coadds2.py --bok
```

### Build One Page
Sometimes a page won't build for a given coadd, so I need to try building just one page to see what is going wrong.

From html directory (```/data-pool/Halpha/html-dev/```), run the following:
```
python ~/github/Virgo/programs/build_web_coadds2.py --oneimage /data-pool/Halpha/coadds/all-virgo-coadds/VF-126.689+25.476-INT-20190208-lmp010-r-shifted.fits
```

## Build Webpage Index
Run from `/data-pool/Halpha/html-dev/coadds` directory

```
python ~/github/Virgo/programs/build_coadd_index.py
```

## Rsync files to fitsxfr

```
rsync -avz coadds fitsxfr.siena.edu:/var/www/html/fits/virgo/. 
```

# Rebuild coadd and then all the way through webpage

```
cd /data-pool/Halpha/processed/BOK2021-22/
python ~/github/HalphaImaging/python3/BOK_run_swarp.py --swarp --onetarget VFID2621_r
cp VF-173.556+33.913-BOK-20210418-VFID2621*.fits /data-pool/Halpha/coadds/all-virgo-coadds/.
cd ../../coadds/all-virgo-coadds
rm VF-173.556+33.913-BOK-20210418-VFID2621*.cat
python ~/github/HalphaImaging/python3/getzp.py --image VF-173.556+33.913-BOK-20210418-VFID2621-r.fits --instrument b --filter r
python ~/github/HalphaImaging/python3/getzp.py --image VF-173.556+33.913-BOK-20210418-VFID2621-Ha4.fits --instrument b --filter ha
mv VF-173.556+33.913-BOK-20210418-VFID2621*.cat SEcats_getzp/.

python ~/github/halphagui/batch_filterratio.py --oneimage VF-173.556+33.913-BOK-20210418-VFID2621-r.fits
```
Build psf image if necessary
```
cd /data-pool/Halpha/psf-images
```
Run program on one image, but be sure to give the full path
```
python ~/github/halphagui/buildpsf.py --image /data-pool/Halpha/coadds/all-virgo-coadds/VF-246.890+21.523-BOK-20220426-VFID3598-Ha4.fits --bok

```

Then build page
```
cd ../../html_dev/
python ~/github/Virgo/programs/build_web_coadds2.py --oneimage /data-pool/Halpha/coadds/all-virgo-coadds/VF-173.556+33.913-BOK-20210418-VFID2621-r.fits 
```

```
rsync -avz coadds fitsxfr.siena.edu:/var/www/html/fits/virgo/.
```
# 90 Prime Data 2021
We observed during in March and April of 2021 with 90prime using the KPNO Halpha+4nm filter

<!--
## Data Summary

33 pointings

| Primary Target | N_CO | Ngal | Comments |
|-----|-----|----| --|
|VFID0422 | 2 | 3 | |
|VFID0501 | 1|1 ||
|VFID0520 | 1 | 7 ||
|VFID0638 | 2 | 2 ||
|VFID0788 | 1 | 7 ||
|VFID1538 | 1 | 4 | |
|VFID1573 | 5 (1) | 13 (5) ||
|VFID1728 | 1 | 2 ||
|VFID1821 | 2 | 7 ||
|VFID1844 | 1 | 2 ||
|VFID1901 | 1 | 2 ||
|VFID2068 | 3 | 13 (12) ||
|VFID2303 | 2 | 2||
|VFID2357 | 2 | 3 ||
|VFID2484 | 3 (1) | 9 (6) ||
|VFID2488 | 1 | 5 ||
|VFID2593 | 2 | 5 ||
|VFID2621 | 1 | 6 ||
|VFID2704 | 2 | 7 ||
|VFID2911 | 1 | 5 ||
|VFID2947 | 1 | 1 ||
|VFID2997 | 2 | 4 ||
|VFID3106 | 2 | 3 ||
|VFID3299 | 1 | 2 ||
|VFID3459 | 3 | 5 ||
|VFID3780 | 1 | 2 ||
|VFID4796 | 1 | 4 ||
|VFID4894 | 2 | 7 ||
|VFID5541 | 1 | 5 ||
|VFID5695 | 1 | 5 ||
|VFID6253 | 2 | 4 ||
|VFID6406 | 2 | 15 || 
||| |
| Total | | ||
-->
|Filter | Exposures | Exptime |
|---|---|---| 
|r | 5x120sec | 10 min | 
|Ha4 | 5x360sec | 30 min |
| | 10x180sec |  |

The data from UT 2021-04-16 is not great - I have moved it to a junk subfolder.  But I should probably keep it in the main folder and reduce it.  We can reject it at the end if the objects were observed on other dates.

## The pipeline data

- The basic reduction was done and photometric calibration was done by Frank Valdes using the NOAO pipeline
- Each image has 3 associated files

| Suffix | Meaning |
|-------|-------|
| ooi | image |
| oow | weight map |
| ood | data quality; non-zero should not be used |

- I downloaded the data to the virgo vms

```
/mnt/qnap_home/rfinn/Halpha/Bok
```

- The data are in .fits.fz compression.  Need to uncompress the images for swarp.

- I need to make mosaics and then run data through halphagui

## Data Location

I have the data on the virgo vms in 

```
/mnt/qnap_home/rfinn/Halpha/BokNOAOPipeline/
```
## Amplifier Offsets in Pipeline-reduced Data

I made one mosaic and ran getzp on the mosaic.  You can clearly see offsets associated with the individual amplifiers

![Photometric Offsets on 90prime](https://github.com/rfinn/HalphaImaging/blob/master/wiki_images/image.png)

We need to revise reduction plan to get ZP offset for each amplifier.


## Revisiting the 2021 data in Spring 2023

I have run the pipeline-reduced data through to making mosaics already, and all of the images show
ZP offsets in the amps.  I think the best way to deal with this is to run `getzp.py` individual 90Prime images.  The program already has the offsets between instrument and panstarrs across the FOV.  I need to calculate the offset in each amp region, scale the data accordingly (and the ivar images),then write the output.

### Subtract Sky
* Individual images still have the sky, and the sky level is quite uniform between amps and ccds.  I should subtract the sky first, and then get zp offsets.  This way, when I adjust the counts in each amp, the sky levels shouldn't have discontinuities.

 I made a program <a href="https://github.com/rfinn/HalphaImaging/blob/master/python3/BOK_run_swarp.py">BOK_run_swarp.py</a> that handles the post-pipeline reduction.


### Calculate offsets between amps

* This needs to be run on the individual images before creating a mosaic, so this increases the computational time a bit.
* I want to have one target to use for testing.  Using VFID5541 from 2021-04-14.  Starting with r.  Testing is on laptop:/media/rfinn/hdata/BOK2021pipeline/getzp_test/.

* The pipeline images have 4 extensions, 1 for each amp.  Need to define the regions of each amp.

|  CCCD | NAXIS1 | NAXIS2 |
|-------|--------|--------|
| 1 | 4032 | 4096 |
| 2 | 4032 | 4096 |
| 3 | 4032 | 4096 |
| 4 | 4032 | 4096 |


- I wrote a program that makes use of previous programs to subtract the sky and then scale the amps to a common zeropoint.  
- Need to run this on each ksb image.
```python
python ~/github/HalphaImaging/python3/BOK_pipeline_fixampoffsets.py ksb_210414_080604_ooi_r_v1.fits r
python ~/github/HalphaImaging/python3/BOK_pipeline_fixampoffsets.py ksb_210414_075749_ooi_r_v1.fits r
python ~/github/HalphaImaging/python3/BOK_pipeline_fixampoffsets.py ksb_210414_080034_ooi_r_v1.fits r
python ~/github/HalphaImaging/python3/BOK_pipeline_fixampoffsets.py ksb_210414_080319_ooi_r_v1.fits r
python ~/github/HalphaImaging/python3/BOK_pipeline_fixampoffsets.py ksb_210414_080604_ooi_r_v1.fits r
```

- The resulting image looks good cosmetically.  Now need to create the mosaic and see how ZP behaves across FOV.

```python
python ~/github/HalphaImaging/python3/BOK_run_swarp.py --filestring zmksb --combinemasks --sortfiles --swarp --getzp
```

* This crashes when running on r-band only, so then I run getzp separately:
```python
python ~/github/HalphaImaging/python3/getzp.py --image VF-20210414-BOK-VFID5541-r.fits --instrument h --filter r --normbyexptime
```

**The result!**

![Fixed amps on 90Prime](https://github.com/rfinn/HalphaImaging/blob/master/wiki_images/nVF-20210414-BOK-VFID5541-rgetzp-xyresidual-fitted.png)

So now I need to repeat this on all galaxies.  I will run this on grawp. (This didn't work in true parallel mode b/c the nodes can't query panstarrs.  I will have to adapt the code if I want to run the 2022 data through this so that the catalogs are downloaded first on virgo, and then the code can run in parallel.)

* 185 r-band images
* 252 ooi Halpha images


### Create a script to run these in parallel
```
rfinn@localhost:/mnt/qnap_home/rfinn/Halpha/BokNOAOPipeline$ ls ksb*ooi*v1.fits > all_ksb_images
```

# 90Prime 2022 Data

* Frank Valdes is reducing these data with the pipeline.  I did try with theli, but I don't have a solution for the crosstalk.
* Received processed data on 2023-05-30, although this was just the r-band data.   Received Halpha data on 2023-05-31.
* stepping through the post-pipeline reduction.

### Check object names 

```
gethead OBJECT *ooi*.fits.fz
```

There are some frames with no object name, but I think these are just focus frames that I didn't remove.  I will move these to an inactive subfolder.

### Funpack the images

```
funpack *.fits.fz
```

This takes a while, so be patient...


### Subtract Median

NEED TO ADD STEPS HERE

### Fix amp offsets

```
python ~/github/HalphaImaging/python3/BOK_fixamps_wrapper.py
```


# Scripting The Remaining Reduction Steps

Then continue with reduction using  <a href="https://github.com/rfinn/HalphaImaging/blob/master/python3/BOK_run_swarp.py">BOK_run_swarp.py</a> that handles the remaining steps.  I moved both the 2021 and 2022 data to `draco:/data-pool/Halpha/processed/BOK2021-22/`, and I run the remaining steps on the combined 2021-2022 datasets.

The main steps are:

- combine weight image and bad pixel mask for each science image
- (DON'T DO THIS NOW - MEDIAN IS ALREADY SUBTRACTED) <s>subtract median from each science image</s>
- run SE
- run scamp
- run swarp on each target
- run getzp.py

I tried running without doing scamp and swarp.  The mosaics come out ok, but I am having issues with swarp not propagating keywords into the coadd header.  In addition, the coadded images are not normalized by exposure time.  So I could to try running SE and scamp, and then swarp, to see if swarp behaves more predictably.

I took one mosaic all the way through, and solved for the ZP.  I get a ZP of 20.263 whereas the pipeline has 20.361.  I am now going to run swarp on the whole dataset and see if this offset persists, or if this is just one point.  Would much prefer to have a closer agreement.  I can follow up with Frank if the offsets persist for all images.  _It could be a color term in the 90prime filters? - need to check this now that I have implemented Matteo's color transformations._ 




## Running step by step

Updating after doing median subtraction and zeropoint adjustments.


### Combine weight and mask images

The weight `oow` and mask `ood` images have the ksb prefix, so you need to use `--filestring ksb`.  The program will write out `zmksb*weight.fits` to match the prefix of the zapped and median-subtracted images that will be fed into swarp.

To test for one image:
```
python ~/github/HalphaImaging/python3/BOK_run_swarp.py --filestring ksb  --combinemasks --onetarget ksb_210417_082553_ooi_r_v1.fits
```


To run on all images:
```
parallel --eta python ~/github/HalphaImaging/python3/BOK_run_swarp.py --filestring ksb  --combinemasks --onetarget :::: all_ksb_images
```

This will take about 10 min.  Exact timing information:
```
ETA: 401s Left: 523 AVG: 0.82s  local:48/417/100%/0.8s
```

Final timing information:
```
ETA: 0s Left: 0 AVG: 0.82s  local:0/940/100%/0.8s
```
### Sort files

```
python ~/github/HalphaImaging/python3/BOK_run_swarp.py --filestring zmksb --sortfiles
```

### Run SE

> [!NOTE] 
> NOTE: 2024-Jun-27, updated code to copy SE config files b/c symbolic links don't work between different partitions

```
python ~/github/HalphaImaging/python3/BOK_run_swarp.py --filestring zmksb --se
```

### Run Scamp


> [!NOTE]  
> NOTE: updated default.scamp.BOK in June 2024 to use fixed focal plane rather than loose.

```
python ~/github/HalphaImaging/python3/BOK_run_swarp.py --filestring zmksb --scamp
```
### Run Swarp

<!--
> [!WARNING]
> DONE I did not remove the coadds from 2023 before rerunning swarp in 2024.  Need to check the results b/c the names might be different (slight offset in positions) and there could be duplicates.  When swarp is finished, check for remaining coadds from 2023 and remove them.
-->

If starting fresh on draco:
```
screen -r virgo
conda activate virgo (if not already activated)
cd /data-pool/Halpha/processed/BOK2021-22/
```

To run on one field to test:
```
python ~/github/HalphaImaging/python3/BOK_run_swarp.py --filestring zmksb --swarp --onetarget VFID4796_r
```

To run on all fields:
```
python ~/github/HalphaImaging/python3/BOK_run_swarp.py --filestring zmksb --swarp
```



> [!NOTE]
> This take a long time (about an hour)! Can rewrite to use gnu parallel, but I think swarp is already multithreaded, so it's not clear to me how
> much we will gain from gnu parallel.  Probably can't be worse...

> [!NOTE]
> I am rerunning this 2025-12-06 with correct way of calling swarp to fix the pixel scale, and then to use a reference image (and correctly set the pixel scale, center, and image size).  The resulting coadds should be correctly align, alleviating the need to reproject the r-band images.  Will check alignment of coadds and confirm.

> [!NOTE]
> In Feb 2026, I realized that the `default.scamp.BOK` has `WEIGHT_TYPE NONE`, so the coadds were made without using the weight images.  This is not correct, and I need to rebuild coadds.  Also, when combining the `oow` and `ood` images, the masked pixels in the `ood` image should be set to zero.  These will be ignored when making the coadded image in swarp.  This means I also need to remake the .weight.fits files.

2025-12-06: after rerunning swarp, I get 66 coadded r-band images `VF*-r.fits`, and 66 coadded Ha4nm images `VF*Ha4nm.fits`.

```
(virgo) rfinn@draco:/data-pool/Halpha/processed/BOK2021-22$ ls VF*Ha4.fits |wc -l
66
```


<!--

So `BOK_run_swarp.py` already has a `onetarget` argument, and we can use this to run `swarp` using parallel rather than using python's multiprocessing module.



### Aligning Images
> [!NOTE]
> NOTE: While working through the reduction of the Halpha Groups HDI and Mosaic images with Becky Koopmann, I found a bug in how I have been using swarp.  We figured out that I was not using the swarp keywords correctly. Before this fix, I provided a pixel scale but didn't set `PIXSCALE_TYPE MANUAL`, so swarp just ignored the pixel scale command.
in addition, I was providing a center coordinate and image size, but I did not set ` -CENTER_TYPE MANUAL` so the following was ignored:  -`CENTER '+center+' -IMAGE_SIZE '+mosaic_image_size`.  I should remake the coadds.


> [!WARNING]
> This does not work in parallel - skip to the next section.


> [!NOTE]
> NOTE: Revisit this after reconstructing coadds in June 2024 (with fixed focal plane in scamp).  It might not be necessary to align images if the new scamp results are better.  A test case of one indicates that the images are aligned w/out having to shift the r-band image.  Need to run coadds through, build webpages, and then examine the results to see if the alignment issue is fixed. *However, the second test case indicated that shifting is still required.*


Finally closing the loop on a long-known problem regarding the alignment of the BOK r and halpha images.  They look good if you align by the WCS, but not when aligning by pixel.  My solution is to reproject the r-band data on the Halpha data.  We are already doing this with the INT images.  This also makes me wonder if we should be doing with with the HDI images as well.  It could be that it's not as obvious with HDI because of the smaller FOV.

On draco, 

```
cd /data-pool/Halpha/processed/BOK2021-22
ls *Ha4.fits > Ha4_filelist
wc -l Ha4_filelist
```

Should have 66 files in the Ha4_filelist


Then to test with one galaxy

```
python ~/github/HalphaImaging/python3/BOK_align_images_wrapper.py  VF-172.650+35.671-BOK-20210417-VFID2484-Ha4.fits
```
* NOTE: This takes about 90 sec for one image.
* This will create an r-shifted.fits and shifted weight image.  
* TODONE - Need to update downstream code to look for shifted BOK r-band images rather than `r.fits`.


Run the full sample using parallel:

```
parallel --eta python ~/github/HalphaImaging/python3/BOK_align_images_wrapper.py  :::: Ha4_filelist
```

Timing information: 
```
WARNING: FITSFixedWarning: 'datfix' made the change 'Set MJD-OBS to 59288.464342 from DATE-OBS'. [astropy.wcs.wcs]
Killed
ETA: 446s Left: 44 AVG: 10.82s  local:44/22/100%/13.8s 
```

```
ETA: 0s Left: 0 AVG: 19.18s  local:0/66/100%/20.2s 
```

Checked and only 22 images finished correctly

> [!WARNING]
> Not sure why the `Killed` message is appearing.  This did not appear when I ran it on one image only.  Apparently, this does not play nice with gnu parallel.  Might have to run these serially :(

Also tried to limit the number of cpus:
```
parallel --eta --j 25% python ~/github/HalphaImaging/python3/BOK_align_images_wrapper.py  :::: Ha4_filelist
```
but still got `Killed` message.  

```
(virgo) rfinn@draco:/data-pool/Halpha/processed/BOK2021-22$ ls *r-shifted.fits |wc -l
22

```

### Run Image Shifting in Serial
Sadly, this takes a very long time, approximately 90s/image x 66 images = 99 min :(
```
(virgo) rfinn@draco:/data-pool/Halpha/processed/BOK2021-22$ python ~/github/HalphaImaging/python3/BOK_call_align_images_serially.py Ha4_filelist
```



#### Issues

```
FileNotFoundError: [Errno 2] No such file or directory: 'VF-246.890+21.522-BOK-20220425-VFID3598-r.fits'


FileNotFoundError: [Errno 2] No such file or directory: 'VF-266.477+58.350-BOK-20220428-VFID0783-r.fits'

```

-->




## Copy Images to Coadd Directory

In draco
```
cd /data-pool/Halpha/processed/BOK2021-22
cp VF*Ha4*.fits /data-pool/Halpha/coadds/all-virgo-coadds/.
cp VF*r*.fits /data-pool/Halpha/coadds/all-virgo-coadds/.
```

outdated:
```
cp VF*r*shifted*.fits /data-pool/Halpha/coadds/all-virgo-coadds/.
```



## Get Photometric ZP Using PANSTARRS as Reference

```
python ~/github/HalphaImaging/python3/BOK_run_swarp.py  --getzp
```



<!--
# #####################################
# Reducing the 90Prime data with Theli

_this is outdated now - going to use the pipeline reduction instead_

* seems like the pipeline reduction has offsets between each quadrant that haven't been corrected, so I asked Mischa to help make a configuration file for 90prime@BOK2.3m
* I am now trying to use theli to reduce the BOK 90prime data.  

### 20220423 Data

#### Set up for theli

Move to data directory
```
cd /media/rfinn/hdata/BOK2022Apr/20220423/
```
Fix image WCS information using BOK_00_fix_wcs.py:
```
python ~/github/HalphaImaging/python3/BOK_00_fix_wcs.py --help
usage: BOK_00_fix_wcs.py [-h] [--filestring FILESTRING] [--nooverwrite]

optional arguments:
  -h, --help            show this help message and exit
  --filestring FILESTRING
                        Prefix of image files. The default is ut. All images
                        with ut*.fits will be operated on.
  --nooverwrite         Default behavior is to overwrite existing files. Set
                        this to save output as w+input_filename.

```

If image names start with ut, then just run:
```
python ~/github/HalphaImaging/python3/BOK_00_fix_wcs.py
```

Then run the script to sort into bias, flat, and targets
```
python ~/github/HalphaImaging/python3/BOK_01_sort_filters.py
```
#### Start theli
On linux laptop, call the most recent version using
```
theli3 &
```

* Set up the data tree.
* Set instrument to 90Prime@Bok2.3m
* Calibration tasks -> HDU reformatting  (NOTE: this does not seem to work if I run it from the hard drive directory. Needed to reformat external drive - does not work with FAT formatting.)

#### Solving for Photometric Zeropoint

Tested this on one target from 20220423 data using my script to solve for the photometric ZP using panstarrs.  The photometric offsets appear to be much better behaved than with pipeline data.

```python
python ~/github/HalphaImaging/python3/getzp.py --image coadd.fits --filter r --instrument b --flatten 1 --norder 1

```

![image](https://user-images.githubusercontent.com/4580853/222577853-52521c75-93fc-4159-ad64-a00b44bbb880.png)

I ran one round of flattening using a first-order polynomial.

![image](https://user-images.githubusercontent.com/4580853/222580635-093363f5-92c5-4df9-8dd6-4466d1d0dac9.png)

-->





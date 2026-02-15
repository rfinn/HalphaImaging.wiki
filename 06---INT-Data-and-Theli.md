
# WFC Data from the INT

* We have data from 2019 and 2022 that were taken with the Wide-field camera at the INT.
* These data are reduced with theli
* reduction is completed on my linux laptop.

# Reduction of 2022 Data
I am reducing the data on the external sd drive
```
/media/rfinn/ssd4t/rfinn/data/INT
```


## Identify bad files

- log is INT Observing Log in google sheets
- made a junk folder in each day's directory
- moved focus and bad files to junk folder

## Merging data from the run

- I created a folder 2022-allfiles
- I am copying all on the non-junk files into this folder

```
cp 2022050?/r16*.fit 2022-allfiles/.
```

## Sort Files by Type

From the directory with all the files for a given run:

```
python ~/github/HalphaImaging/python3/INT_sort_filters.py
```

This creates a subdirectory for BIAS, SKYFLAT, target-r, target-Halpha, etc.


## Further Reduction with Theli v3

After running fix HDU, be sure to check headers - I found some BIAS frames with invalid WCS info, and it caused theli to crash

```
cd BIAS
gethead CRVAL1 CRVAL2 *.fits
```

If they need to be reset:
```
sethead CRVAL1=359.926700 *.fits
sethead CVRAL2=-0.029070 *.fits
```
seems like these values still caused trouble, whereas the ones below work ok.  Not sure why...
```
sethead CRVAL1=350 *.fits
sethead CVRAL2=1.0 *.fits
```

Then run
- Calibration tasks
  - HDU reformatting
  - Process BIAS
  - Process FLAT
  - Process SCIENCE with BIAS/DARK and FLAT
  - Binned preview

# Reconstructing coadds in December 2025

> [!NOTE]
> Becky and I finally tracked down a bug in how I was calling swarp such that the reference image option never worked correctly.  As a result, I am remaking the coadds so that they are aligned and we don't need to do the extra shifting of the rband image.

## Locating Data

* data files were in several different locations.  These data were reduced before I got draco, so I was constantly shifting data between multiple backup drives, VMS, linux laptop, ... ugh
* found all of the files in some form on draco and other drives
* moved them all to `draco:/data-pool/Halpha/processed/`

| Observing Run | Folder |N Pointings |
|---|---|---|
| 2019 Feb04-Feb11 | 2019febINT-all | 82|
| 2019 May 29 - Jun 03 | 2019nelvy-all |9 |
| 2022 May 01 - May 05 | 2022MayINT-allfiles-v2 |38 |

## Steps to Create Coadds

### All images for a pointing in one directory

* for 2019Feb and 2022, the data were split by target and filter, but we want all the files for a given target in one folder.  This was already set up correctly for 2019nelvy-all.

```
cd 2019febINT-all
python ~/github/HalphaImaging/python3/INT_gather_pointing_images.py --testing
```

when ready to run
```
python ~/github/HalphaImaging/python3/INT_gather_pointing_images.py
```

I had to make a different script for the 2022 data because: (1) the data in each folder was _PAS, so sky was already subtracted; (2) the folders were named, e.g. `target-Halpha_0`.

```
cd /data-pool/Halpha/processed/2022MayINT-allfiles-v2/
python ~/github/HalphaImaging/python3/INT_gather_pointing_images_2022.py --testing
```

when ready to pull the trigger:
```
python ~/github/HalphaImaging/python3/INT_gather_pointing_images_2022.py
```
### Add CCD as the INSTRMNT in the image headers

This will allow scamp to treat each CCD separately.  I already had a program `INT_add_inst_header.py` that adds a field called `INSTRMNT` to the header.

```
matchstrings = ['WFC*1PA.fits','WFC*2PA.fits','WFC*3PA.fits','WFC*4PA.fits']
instruments = ['INTWFC1','INTWFC2','INTWFC3','INTWFC4']
```

The `default.scamp.INT` then has the instrument set to group by filter and ccd. 

```
ASTRINSTRU_KEY         FILTER,INSTRMNT        # FITS keyword(s) defining the astrom
STABILITY_TYPE         INSTRUMENT      # EXPOSURE, PRE-DISTORTED or INSTRUMENT
```

I also changed the `MOSAIC_TYPE` to
```
MOSAIC_TYPE            FIX_FOCALPLANE       # UNCHANGED, SAME_CRVAL, SHARE_PROJAXIS,
                                       # FIX_FOCALPLANE or LOOSE
```
because this worked better for the 90Prime coadds.

#### 2019 Feb Data
A second program, `INT_add_inst_header_parallel.py` is a wrapper for `INT_add_inst_header.py` that set up to use with gnu parallel.

First, create a list of all the target directories.
```
(virgo) rfinn@draco:/data-pool/Halpha/processed/2019febINT-all$ ls -d pointing??? > alldir_list
ls -d pointing???? >> alldir_list
```

To test on one pointing:
```
python ~/github/HalphaImaging/python3/INT_add_inst_header_parallel.py pointing001
```

This gives the following output:
```
(virgo) rfinn@draco:/data-pool/Halpha/processed/2019febINT-all$ python ~/github/HalphaImaging/python3/INT_add_inst_header_parallel.py pointing001
chip  1  updating  15  files
chip  2  updating  15  files
chip  3  updating  15  files
chip  4  updating  15  files
```

#### Running Parallel Does Not Work - skip this!
(doesn't seem to like this - maybe too much disk I/O?) If that looks good, then run with gnu parallel:
```
parallel --eta  python ~/github/HalphaImaging/python3/INT_add_inst_header_parallel.py :::: alldir_list 
```

#### Running in serial
Make sure you are in the parent directory that contains the merged files for each pointing.
```
cd /data-pool/Halpha/processed/2019febINT-all
```

```
python ~/github/HalphaImaging/python3/INT_add_inst_header_wrapper.py alldir_list 
```

NOTE: getting a lot of errors on first attempt:

```
Working on directory pointing073
chip  1  updating  16  files
WARNING: File may have been truncated: actual file length (17432576) is smaller than the expected size (33431040) [astropy.io.fits.file]
Traceback (most recent call last):
  File "/home/siena.edu/rfinn/github/HalphaImaging/python3/INT_add_inst_header.py", line 35, in <module>
    hdu.writeto(f,overwrite=True,output_verify='ignore')
  File "/home/rfinn/anaconda3/envs/virgo/lib/python3.10/site-packages/astropy/io/fits/hdu/hdulist.py", line 950, in writeto
    hdu._writeto(hdulist._file)
  File "/home/rfinn/anaconda3/envs/virgo/lib/python3.10/site-packages/astropy/io/fits/hdu/base.py", line 681, in _writeto
    self._writeto_internal(fileobj, inplace, copy)
  File "/home/rfinn/anaconda3/envs/virgo/lib/python3.10/site-packages/astropy/io/fits/hdu/base.py", line 687, in _writeto_internal
    data_offset, data_size = self._writedata(fileobj)
  File "/home/rfinn/anaconda3/envs/virgo/lib/python3.10/site-packages/astropy/io/fits/hdu/base.py", line 633, in _writedata
    size += self._writedata_direct_copy(fileobj)
  File "/home/rfinn/anaconda3/envs/virgo/lib/python3.10/site-packages/astropy/io/fits/hdu/base.py", line 663, in _writedata_direct_copy
    raw = self._get_raw_data(self._data_size, 'ubyte', self._data_offset)
  File "/home/rfinn/anaconda3/envs/virgo/lib/python3.10/site-packages/astropy/io/fits/hdu/base.py", line 522, in _get_raw_data
    return self._file.readarray(offset=offset, dtype=code, shape=shape)
  File "/home/rfinn/anaconda3/envs/virgo/lib/python3.10/site-packages/astropy/io/fits/file.py", line 324, in readarray
    return np.ndarray(shape=shape, dtype=dtype, offset=offset,
TypeError: buffer is too small for requested array

Working on directory pointing075


```

made one comparison:

```
(virgo) rfinn@draco:/data-pool/Halpha/processed/2019febINT-all$ ls -l allimages/rband/WFC.r.2019-02-05T21:31:41.6_4PA.fits
-rw-rw-rw- 1 rfinn domain users 33431040 Jan  2  2021 allimages/rband/WFC.r.2019-02-05T21:31:41.6_4PA.fits
(virgo) rfinn@draco:/data-pool/Halpha/processed/2019febINT-all$ ls -l pointing001/WFC.r.2019-02-05T21:31:41.6_4PA.fits
-rw-rw-r-- 1 rfinn domain users 5760 Dec 31 17:16 pointing001/WFC.r.2019-02-05T21:31:41.6_4PA.fits
```
so the file is in fact corrupted!  

Updated `INT_add_inst_header.py` to look for an older version of the file in 
```
                    if 'WFC.r.' in f:
                        altfile = f"/data-pool/Halpha/processed/2019febINT-all/allimages/rband/{f}"
                    else:
                        altfile = f"/data-pool/Halpha/processed/2019febINT-all/allimages/Halpha/{f}"
```

Tested for `pointing001` and it seems to work.  restarting program...

#### 2022 Data

```
cd /data-pool/Halpha/processed/2022MayINT-allfiles-v2
ls -d target_* > dirlist
```

Test on one directory:
```
cd target_0
python ~/github/HalphaImaging/python3/INT_add_inst_header.py 
```

This results in the following output:
```
(virgo) rfinn@draco:/data-pool/Halpha/processed/2022MayINT-allfiles-v2/target_0$ python ~/github/HalphaImaging/python3/INT_add_inst_header.py 

Working on directory /data-pool/Halpha/processed/2022MayINT-allfiles-v2/target_0
chip  1  updating  15  files
chip  2  updating  15  files
chip  3  updating  15  files
chip  4  updating  15  files
```

Now ready to try the full sample.
```
cd /data-pool/Halpha/processed/2022MayINT-allfiles-v2
```

call program:
```
python ~/github/HalphaImaging/python3/INT_add_inst_header_wrapper.py dirlist
```
> [!NOTE]
> No corrupted files in 2022 data!

## Running Source Extractor


Despite the biased name, `INT_scamp_swarp.py` handles the remaining steps needed to make coadds of the INT data.

First, reattach to virgo screen.
```
screen -r virgo
```
> [!NOTE]
> When rebuilding the coadds in DEC2025/JAN2026, I created 3 different screen sessions to process each run.  Most of the code is running in serial, so this helps speed it up a bit.

And if necessary, load the virgo conda environment:
```
conda activate virgo
```

Move to directory that contains all the pointing folders for a given run:
```
cd /data-pool/Halpha/processed/2022MayINT-allfiles-v2
```

Test on one pointing:
```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --help
```

```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --filestring WFC --se --testing
```

This hangs - not sure why - but it seemed to run SE on every image.  Updated program to run SE in serial.

```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --filestring WFC --se > int_scamp_swarp.se.output
```

## Add the instrument to the SE catalogs
We need to have the instrument in the SE catalog headers so that scamp can group by filter and ccd.  I tried to do this automatically with SE by putting INSTRMNT and FILTER in the default.param file, but this didn't work.  Instead, I am adding the instrument manually to the hdu[2] header in the SE cats.

create a list of directories
```
ls -d pointing* > dirlist
```

Test on one directory:
```
python ~/github/HalphaImaging/python3/INT_add_inst_se_cat_wrapper.py --dirlist dirlist  --testing
```

Then run on all:
```
python ~/github/HalphaImaging/python3/INT_add_inst_se_cat_wrapper.py --dirlist dirlist  
```

## Move Short Exposure Time Images
During the 2022 run, we took some 15 sec exposures in r-band, probably just for alignment purposes.  Need to move these out of the way so they don't interfere with the downstream steps.

Test on one directory:
```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --moveshort --testing
```

Run on full sample:
```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --moveshort  > int_scamp_swarp.moveshort.out
```
## Running Scamp
> [!WARNING]
> Scamp will not generate the diagnostic plots when run inside the `virgo` conda environment.  I made a `scamp` environment that has just the min required python modules and will create the plots.

Deactivate `virgo` 

```
conda deactivate virgo
conda activate scamp
```

```
cd /data-pool/Halpha/processed/2019nelvy-all
```

Test code on one directory:
```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --filestring WFC --scamp --testing
```

If that looks ok, run on the full sample:
```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --filestring WFC --scamp > int_scamp_swarp.scamp.output
```

## Subtract Median from Each Image

> [!NOTE]
> You don't need to run this again if you have to rerun source extractor.  Just copy the updated headers (see next section).

Go back to virgo environment
```
conda deactivate
conda activate virgo
```

Then test one directory
```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --filestring WFC --submedian --testing
```

You can check that values are reasonable and consistent using:
```
gethead SKYMED SKYSTD target_0/mWFC*.fits
```

Then run the full sample
```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --filestring WFC --submedian > int_scamp_swarp.submedian.output
```

> [!NOTE]
> The 2019 Nelvy data had a global sky value subtracted from each chip.  This is stored in the header under `SKYVALUE`. So when running `subtract_median.py`, the `MEDSKY` values in the header are close to zero, and the `SKYVALUE` values should be used instead.  The `SKYSTD` value that is generated by `subtract_median.py` should be reliable.


## Copy scamp headers
```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --filestring WFC --copyscampheader
```

## Get offsets among ccds
First run SE on the `mWFC` images:

```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --filestring mWFC --se 
```

Then clear the panstarrs catalogs (if running a second time...)
```
rm pointing*/*pan*.csv
```

Then get offsets.

Test one directory:
```
python ~/github/HalphaImaging/python3/INT_get_ccd_offsets_wrapper.py --filestring mWFC --dirlist dirlist --testing
``` 

Then run on all the targets/pointings:
```
python ~/github/HalphaImaging/python3/INT_get_ccd_offsets_wrapper.py --filestring mWFC --dirlist dirlist > get_ccd_offsets.out
```

which calls the following program in each directory in dirlist
```
python ~/github/HalphaImaging/python3/INT_get_ccd_offsets.py
```

## Fixing Scamp Failures
> [!TIP]
> Running scamp more than once can fix bad results in the first pass!!!

When checking the output from `INT_get_ccd_offsets.py`, the resulting scale factor for some pointings are nans or significantly different from the rest (see [Halpha Analysis Notes](https://docs.google.com/document/d/1qKDtfDgGn0Hdb6YGFTZNuHf0JhhdqjsYYen2AYpP5Ck/edit?usp=sharing) for more details).  I examined each case individually to identify and rectify the problem.

When starting the debugging process for a pointing, first, check headers to look for any images with bad wcs:
```
gethead CRVAL1 CRVAL2 CRPIX1 CRPIX2 pointing022/WFC.H*.fits |less
```

Then check scamp plots:
```
rsync -avz draco:/data-pool/Halpha/processed/2019febINT-all/pointing022/"*"png pointing022/.
open pointing022/*.png
```

```
conda deactivate
conda activate scamp
rm pointing005/WFC.r.*cat
rm pointing005/WFC.r.*head
```
rerun se and scamp (if adjusting scamp parameters)
```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --filestring WFC --onedir pointing005 --se
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --filestring WFC --onedir pointing005 --scamp
```
From laptop:
```
cd /Users/rfinn/research/Virgo/Halpha/remaking-int-coadds-2025Dec/2019febINT-all
```
check scamp plots:
```
scp draco:/data-pool/Halpha/processed/2019febINT-all/pointing005/"*"png pointing005/.
open pointing005/*.png
```

If results look good, rerun se to use the new headers:
```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --filestring WFC --onedir pointing005 --se
```

If the first solution was really bad, you may need to redownload the panstarrs catalog
```
rm pointing005/*WFC*.csv
cd pointing005 
python ~/github/HalphaImaging/python3/INT_get_ccd_offsets.py --filestring WFC
```

```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --filestring WFC --copyscampheader --onedir pointing005
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --filestring mWFC --onedir pointing005 --se
```

```
cd pointing005 
python ~/github/HalphaImaging/python3/INT_get_ccd_offsets.py --filestring mWFC
```



### view SE catalogs in jupyter notebook
rerun se to get catalogs that take new scamp headers into account
```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --filestring WFC --onedir pointing005 --se
```
from laptop:
```
scp draco:/data-pool/Halpha/processed/2019febINT-all/pointing005/WFC"*"cat pointing005/.
scp draco:/data-pool/Halpha/processed/2019febINT-all/pointing005/mWFC"*"csv pointing005/.
```
then make a new cell in jupyter notebook and plot SE catalogs with panstarrs catalog to make sure alignment is ok.

### redo get offsets
```
conda activate scamp
```

```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --filestring mWFC --onedir pointing005 --se
cd pointing004
python ~/github/HalphaImaging/python3/INT_get_ccd_offsets.py --filestring mWFC
```

## Create Constant Weight Images
To test on one directory
```
python ~/github/HalphaImaging/python3/INT_make_constant_weights_wrapper.py --filestring mWFC --dirlist dirlist --testing
```

To run on the full sample:
```
python ~/github/HalphaImaging/python3/INT_make_constant_weights_wrapper.py --filestring mWFC --dirlist dirlist > int_make_contant_weights.out
```
## Running Swarp
Make sure you are in the right conda environment:
```
conda activate virgo
```

Run in the directories for each run.  So for the 2025/2026 rebuild, the directories are:

```python
/data-pool/Halpha/processed/2019febINT-all
/data-pool/Halpha/processed/2019nelvy-all
/data-pool/Halpha/processed/2022MayINT-allfiles-v2
```

To run/test on the first subdir:
```
cd /data-pool/Halpha/processed/2019febINT-all
```

Then run the python command:
```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --filestring mWFC --swarp --testing
```

> [!NOTE]
> I installed thinlinc on draco and macbook in Feb 2026, so I can run ds9 and inspect images within thinlinc window.  This is SOOOO much easier than copying files!


If not running thinlinc, then you can inspect the result by copying coadds to macbook.

```
cd /Users/rfinn/research/Virgo/Halpha/remaking-int-coadds-2025Dec/2022MayINT-allfiles-v2/target_0
rsync -avz draco:/data-pool/Halpha/processed/2022MayINT-allfiles-v2/target_0/"*"coadd"*".fits
```


```
python ~/github/HalphaImaging/python3/INT_scamp_swarp.py --filestring mWFC --swarp > int_scamp_swarp.swarp.output
```

## Run getzp to flatten images
> [!NOTE]
> Jan 2026: Made updates to filter transformations in `getzp.py`, and incorporated BOTH INT halpha images (previously only had the `Halpha197` filter.  Now ready to rerun on INT images.


```
python ~/github/HalphaImaging/python3/batch_getzp_INT2026.py pointing060
```

```
parallel --eta python ~/github/HalphaImaging/python3/batch_getzp_INT2026.py :::: dirlist > getzp.output
```

> [!NOTE]
> the eta line seems like it's not updating, but it just takes a while!  

## Renaming Coadds
Move to the top-level directory that contains subdirs for each run: `draco:/data-pool/Halpha/processed`

Test the renaming program and inspect output directory/names
```
python ~/github/HalphaImaging/python3/INT_gathercoadds_2026remake.py --testing
```

If the output names look ok, then run
```
python ~/github/HalphaImaging/python3/INT_gathercoadds_2026remake.py
```
## Inspecting Coadds
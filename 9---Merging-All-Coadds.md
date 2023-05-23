## Create a directory containing all of the coadds

from `(base) rfinn@virgof:/media/rfinn/hdata/coadds/all-virgo-coadds `

```
ln -s /media/rfinn/hdata/coadds/virgo-coadds-INT-2022/*.fits .
ln -s /media/rfinn/hdata/coadds/virgo-coadds-INT-2019-Jun/*.fits .
ln -s /media/rfinn/hdata/coadds/virgo-coadds-INT-2019-Feb/*.fits .
ln -s /media/rfinn/hdata/coadds/virgo-coadds-HDI/*.fits .
ln -s /media/rfinn/hdata/coadds/virgo-coadds-BOK-2021-pipeline/*.fits .
```
## Build PSF images

```
cd /media/rfinn/hdata/psf-images
python ~/github/halphagui/batch_buildpsf.py --coaddir /media/rfinn/hdata/coadds/virgo-coadds-INT-2019-Feb/ --int 
python ~/github/halphagui/batch_buildpsf.py --coaddir /media/rfinn/hdata/coadds/virgo-coadds-INT-2019-Jun/ --int
```
## Run getzp for all galaxies

Wrote batch_getzp.py to run this on all of the coadds.

```
cd /media/rfinn/hdata/coadds/all-virgo-coadds/
python ~/github/HalphaImaging/python3/batch_getzp.py
```
## Get Filter Ratios

Get filter ratio, and save plot in plots/ subdirectory

TODO: UPDATE INSTRUCTIONS AND BUILD CODE TO BATCH FILTER RATIO PROGRAM

## Build Web Pages

```
cd /media/rfinn/hdata/coadds/all-virgo-coadds/
python ~/github/Virgo/programs/build_web_coadds2.py
```

## Build Webpage Index
TODO: UPDATE THE INSTRUCTIONS HERE!!!
```
/home/rfinn/github/Virgo/programs/build_coadd_index.py
```
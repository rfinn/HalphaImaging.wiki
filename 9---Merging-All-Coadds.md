## Create a directory containing all of the coadds

from `(base) rfinn@virgof:/media/rfinn/hdata/coadds/all-virgo-coadds `

```
ln -s /media/rfinn/hdata/coadds/virgo-coadds-INT-2022/*.fits .
ln -s /media/rfinn/hdata/coadds/virgo-coadds-INT-2019-Jun/*.fits .
ln -s /media/rfinn/hdata/coadds/virgo-coadds-INT-2019-Feb/*.fits .
ln -s /media/rfinn/hdata/coadds/virgo-coadds-HDI/*.fits .
ln -s /media/rfinn/hdata/coadds/virgo-coadds-BOK-2021-pipeline/*.fits .
```

## Run getzp for all galaxies

Wrote batch_getzp.py to run this on all of the coadds.

```
cd /media/rfinn/hdata/coadds/all-virgo-coadds/
python ~/github/HalphaImaging/python3/batch_getzp.py
```

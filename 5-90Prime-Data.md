# 90 Prime Data
- we observed during the spring 2021 at 90prime using the KPNO Halpha+4nm filter
- the basic reduction was done and photometric calibration was done using the NOAO pipeline
- I need to make mosaics and then run data through halphagui


# The data

I downloaded the data to the virgo vms

```
/mnt/qnap_home/rfinn/Halpha/Bok
```
The data are in .fits.fz compression.  Need to uncompress the images for swarp.

| Suffix | Meaning |
|-------|-------|
| ooi | image |
| oow | weight map |
| ood | data quality; non-zero should not be used |
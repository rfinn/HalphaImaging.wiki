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



# Data Summary

* 36 pointings

|Filter | Exposures | Exptime |
|---|---|---| 
|r | 5x120sec | 10 min | 
|Ha4 | 5x360sec | 30 min |
| | 10x180sec |  |


# Data Location

I have the data on the virgo vms in 

```
/mnt/qnap_home/rfinn/Halpha/Bok
```

# Scripting Reduction

I made a program <href="https://github.com/rfinn/HalphaImaging/blob/master/python3/BOK_run_swarp.py">BOK_run_swarp.py</a> that handles the post-pipeline reduction.

The main steps are:

- combine weight image and bad pixel mask for each science image
- subtract median from each science image
- run SE on each science image
- run scamp on all science images
- run swarp on each target
- run getzp.py

I tried running without doing scamp and swarp.  the mosaics come out ok, but I am having issues with swarp not propagating keywords into the coadd header.  In addition, the coadded images are not normalized by exposure time.  So I am going to try running SE and scamp, and then swarp, to see if swarp behaves more predictably...

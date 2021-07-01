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
- run swarp on each target
- run getzp.py

I tried running without doing scamp and swarp.  the mosaics come out ok, but I am having issues with swarp not propagating keywords into the coadd header.  In addition, the coadded images are not normalized by exposure time.  So I could to try running SE and scamp, and then swarp, to see if swarp behaves more predictably.

I took one mosaic all the way through, and solved for the ZP.  I get a ZP of 20.263 whereas the pipeline has 20.361.  I am now going to run swarp on the whole dataset and see if this offset persists, or if this is just one point.  Would much prefer to have a closer agreement.  I can follow up with Frank if the offsets persist for all images.  It could be a color term in the 90prime filters?


## Running step by step

```
python ~/github/HalphaImaging/python3/BOK_run_swarp.py --filestring ksb --submedian --combinemasks
```

```
python ~/github/HalphaImaging/python3/BOK_run_swarp.py --filestring ksb --sortfiles
```

```
python ~/github/HalphaImaging/python3/BOK_run_swarp.py --filestring ksb --swarp
```


```
python ~/github/HalphaImaging/python3/BOK_run_swarp.py --filestring ksb --getzp
```








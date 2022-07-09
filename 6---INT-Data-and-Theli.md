# 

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
cp 20220501/r16*.fit 2022-allfiles/.
```

## Sort Files by Type

From the directory with all the files for a given run:

```
python ~/github/HalphaImaging/python3/INT_sort_filters.py
```

This creates a subdirectory for BIAS, SKYFLAT, target-r, target-Halpha, etc.

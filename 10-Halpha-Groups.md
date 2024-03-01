Processing the Halpha imaging for the group survey.

# HDI

* Becky has made a file in each directory that contains the list of bad/junk files
* Should I pool all of the files from a given run, or reduce each night separately???  On `Using processHDI.py` page, I pool data from a given run for Virgo, so I will stick with that.


## 2014a Data

* Following intructions on [processHDI page](https://github.com/rfinn/HalphaImaging/wiki/03---Using-processHDI.py) 
* starting with `kpno2014/20140423/`

### Command Sequence
Running the following commands

```
conda activate virgo
```

```
cd /data-pool/HalphaGroups/hdi/kpno2014/20140423
```

```
python ~/github/HalphaImaging/python3/uat_mvjunk.py
```

```
python ~/github/HalphaImaging/processHDI.py --trim --zap --groupflat --flatwdome --fixheader 
```


## 2015a Data

## 2016a Data

## 2016b Data

## 2017a Data

## 2018a Data
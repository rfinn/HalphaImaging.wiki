# Installation

## Create a new conda environment 

```
conda create -n halpharedux python=3.10
```

## Install requirements

from the `HalphaImaging` github directory, type:

```
pip install -r requirements.txt 
```

## Install Swarp

```
conda install conda-forge::astromatic-swarp
```

# Other Notes
## To create an updated list of requirements
This is only necessary if some piece of code was updated.

```
pip list --format=freeze > requirements.txt
```

## To save the conda environment 
Based on [this webpage](https://conda.io/projects/conda/en/latest/user-guide/cheatsheet.html).

```
conda export --from-history>halpharedux.yml
```

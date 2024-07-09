# Create a new conda environment 

Using the `halpharedux.yml` file in the `HalphaImaging` repository, type:

```
conda env create -n ENVNAME --file ENV.yml
```

# Install Swarp

```
conda install conda-forge::astromatic-swarp
```


# To create an updated yml file

Based on [this webpage].(https://conda.io/projects/conda/en/latest/user-guide/cheatsheet.html)

```
conda export --from-history>halpharedux.yml
```

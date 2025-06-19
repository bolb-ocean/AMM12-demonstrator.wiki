# Tutorial 4: Create domain configuration files and update the bathymetry

This tutorial aim at providing guidelines to update the bathymetry of a NEMO regional configuration from scratch. In particular, it details how to create a domain configuration file from an external bathymetry, and gives insights on how to update the bathymetry at coastlines and provides link to tutorials to create boundary & initial conditions afterwards. 

## Step 1: Download an external bathymetry file

The first thing to do is to download an external bathymetry file in netcdf format. Here is some links to external bathymetry sources:
* The GEBCO bathymetry: https://www.gebco.net/data-products/gridded-bathymetry-data
* The EMODNET bathymetry: https://emodnet.ec.europa.eu/en

In this tutorial, we use a GEBCO_2020 file, but the steps are the same for any bathymetry dataset.


_Note that the EMODNET bathymetry is distributed in tiles, you will need to merge the tiles beforehand, NEMO requires an unique netcdf file for the bathymetry input._

## Step 2: Compute the DOMAINcfg tool

The first step is to compute the DOMAINcfg NEMO tool. Follow the steps in the [NEMO user guide](https://sites.nemo-ocean.io/user-guide/tools.html) to compile the tool.

## Step 3: create the domain configuration file

To run, the NEMO model needs a domain configuration file, the domain_cfg file, which contains the horizontal and vertical grid structure, land-sea mask, bathymetry, scale factors, and other static information needed to define the model's spatial configuration. The file is provided within the [AMM12 configuration input files](https://gws-access.jasmin.ac.uk/public/nemo/sette_inputs/), but is based on an outdated bathymetry. Thus, this tutorial will explain how to compute a domain configuration file from an external bathymetry.

The DOMAINcfg tool is designed to create the domain_cfg file. First, link the tool into your working directory, 

``` 
cd YOUR_WORKING_DIR
ln -fs {NEMO_DIR}/tools/DOMAINcfg/make_domain_cfg.exe .
```
Then, retrieve the domain_cfg namelist [here](namelist_link] and put it into your working directory





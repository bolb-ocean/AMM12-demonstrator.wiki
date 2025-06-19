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
Then, retrieve the domain_cfg namelist example [here](https://github.com/bolb-ocean/AMM12-hackathon/blob/main/NAMELISTS/namelist_cfg_domcfg_AMM12_from_GEBCO) and put it into your working directory. Depending on the bathymetry you use, you will have to change the name of the bathymetry file, and the name of the bathymetry, latitude and longitude variables at the lines:

```
   cn_topo     =  'YOURFILENAME.nc'             ! external topo file (nn_bathy =1)
   cn_bath     =  'BATHY_NAME'                 ! topo name in file  (nn_bathy =1)
   cn_lon      =  'LON_NAME'                    ! lon  name in file  (nn_bathy =1)
   cn_lat      =  'LAT_NAME'                    ! lat  name in file  (nn_bathy =1)
```
Then, launch the domain_cfg tool:

``` 
./make_domain_cfg.exe 
```

At this step, you should have as output a new domain_cfg.nc file, with the GEBCO bathymetry. 

Note: with the version of nemo 5.0.1, the domain_cfg tool 

## Step 5: Updating the bathymetry with BMGtool

Usually, bathymetry datasets are defined on the lowest tide point, which means that area that undergo tidal immersion cycles are considered as land points. Thus, mismatches with the coastlines can occur. In order to refine the coaslines, you can download the BMG tool from IFREMER (https://mars3d.ifremer.fr/Les-outils/BathyMeshGridTOOLS) which is very useful to refine the bathymetry.

_Note: BMGtools was develloped for previous NEMO versions (<= 3.6), but we included a script [here](https://github.com/bolb-ocean/AMM12-hackathon/blob/main/SCRIPTS/BATHYMETRY_TOOLS/create_coords_and_bathy_BMG.sh) to create a coordinates_BMG.nc and a bathy_BMG.nc compatible with BMG from the NEMO5. domain_cfg file (check the file names within the script)._

``` 
chmod +x create_coords_and_bathy_BMG.sh
./create_coords_and_bathy_BMG.sh
``` 
Then, go to the BMGtools folder, and launch BMGtools:

``` 
./CheckBMG.sh
``` 

Go to "files" and select "Open files", and then select "NEMO" as grid file format, and load both coordinates_BMG.nc and a bathy_BMG.nc as coordinates and bathymetry file. You can also load coastline files such as gshhs coastline [available here](https://github.com/bolb-ocean/AMM12-hackathon/blob/main/INPUTS/global_gshhs_h.line.tar.gz).

Notes:
* If BMGtool does not manage to open the file




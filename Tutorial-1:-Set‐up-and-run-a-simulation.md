
### Step 1 - download and install NEMO

The NEMO user guide includes detailed instruction on how to install and compile NEMO and can be viewed here: https://sites.nemo-ocean.io/user-guide/install.html#introduction 
<br> This guide will assume that you have been able to compile NEMO successfully. 

### Step 2 - Compile the AMM12 configuration

Build NEMO following the instructions above. Be sure to specify the AMM12 reference configuration using the -r option:
<br> &ensp; ./makenemo –m 'auto' –r AMM12 -n 'MY_AMM12'

### Step 3 - Download AMM12 forcings

2. Download and unzip the AMM12 configuration input files [here](https://gws-access.jasmin.ac.uk/public/nemo/sette_inputs/).
    * untar the data: tar -xvzf AMM12_v5.0.1.tar.gz

The folder will have the following structure: 

    * A "bdydata" folder which provides daily tidal forcing at the boundaries for the period 2012-01-01 to 2012-01-10.
    * A "fluxes" folder containing daily surface fluxes, stress and sea surface temperature for the period 2012-01-01 to 2012-01-10.
    * Rivers forcing file "amm12_rivers.nc" which provides daily river forcing for the the period 2012-01-01 to 2012-01-10. Note the Baltic boundary is included within the river file and is specified as a river source. Unlike ordinary river points these Baltic inputs also include salinity and temperature data.
    * 2 restart files "amm12_restart_oce.nc" and "amm12_restart_oce_rk3.nc" which provide salinity and temperature initial conditions.
    * 2 domain files "AMM_R12_sco_domcfg.nc" and "coordinates.bdy.nc". The first is a prebuilt domain for AMM12. The second provides the coordinates for rebuilding the domain. 

### Step 4: Run an AMM12 simulation
3. Copy the forcing files into your experiment directory e.g. cp -r AMM12_forcings/* /nemo_5.0.1/cfgs/MY_AMM12/.
4. At this point we recommend making a copy of your NEMO build after successfully following the previous steps. This allows you to perform new runs or rebuild nemo from a clean install. [newrun.sh] shows an example script for this. 

```./mpirun -np 16 ./nemo```

For a brief summary of good practice with experiments: 
1. If you want to change any NEMO code (.f90 files or files in src) you will need to recompile. Here it is recommended to copy your whole nemo build before making changes. 
2. If you want to change forcings, namelist options, .xml files, you do not need to recompile NEMO. Here you can make a new copy of NEMO or just a copy of your cfgs/MY_AMM12/EXP$$ folder.

You will see an example of 1. in the "[adding new diagnostic section]", and 2. in "[turning tides off and on section]"

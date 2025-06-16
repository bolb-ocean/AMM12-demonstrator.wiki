What to do to run AMM12
The NEMO user guide includes detailed instruction on how to install and compile NEMO and can be viewed here: https://sites.nemo-ocean.io/user-guide/install.html#introduction 
<br> This guide will assume that you have been able to compile NEMO successfully however we have included steps to aid the user with building AMM12 specifically:
1. Build NEMO following the instructions above. Be sure to specify the AMM12 reference configuration using the -r option:
<br> &ensp; ./makenemo –m 'auto' –r AMM12 -n 'MY_AMM12'
2. Download and unzip the tarball [git link here].
    * e.g. gzip AMM12_v5.0.1.tar.gz 
    * Then tar -xvf AMM12_v5.0.1.tar
<br>The folder will have the following structure: 
    * A "bdydata" folder which provides daily tidal forcing at the boundaries for the period 2012-01-01 to 2012-01-10.
    * A "fluxes" folder containing daily surface fluxes, stress and sea surface temperature for the period 2012-01-01 to 2012-01-10.
    * Rivers forcing file "amm12_rivers.nc" which provides daily river forcing for the the period 2012-01-01 to 2012-01-10. Note the Baltic boundary is included within the river file and is specified as a river source. Unlike ordinary river points these Baltic inputs also include salinity and temperature data.
    * 2 restart files "amm12_restart_oce.nc" and "amm12_restart_oce_rk3.nc" which provide salinity and temperature initial conditions.
    * 2 domain files "AMM_R12_sco_domcfg.nc" and "coordinates.bdy.nc". The first is a prebuilt domain for AMM12. The second provides the coordinates for rebuilding the domain. 
3. Copy the forcing files into your experiment directory e.g. cp -r AMM12_forcings/* /nemo_5.0.1/cfgs/MY_AMM12/.
4. At this point we recommend making a copy of your NEMO build after successfully following the previous steps. This allows you to perform new runs or rebuild nemo from a clean install. [newrun.sh] shows an example script for this. 

Step 1: download NEMO => link to User guide
Step 2: compile NEMO    => link to User guide
Step 3: download the AMM12 files: https://gws-access.jasmin.ac.uk/public/nemo/sette_inputs/
Step 4: launch NEMO

Guidance on good practice for running different experiments: Keeping a fresh NEMO copy, copying a reference experiment, using MY_SRC, changing namelist and checking it worked (ocean.output)

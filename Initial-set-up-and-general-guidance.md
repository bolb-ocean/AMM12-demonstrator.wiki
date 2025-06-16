What to do to run AMM12
The NEMO user guide includes detailed instruction on how to install and compile NEMO and can be viewed here: https://sites.nemo-ocean.io/user-guide/install.html#introduction 
<br> This guide will assume that you have been able to compile NEMO successfully however we have included steps to aid the user with building AMM12 specifically:
* For building NEMO be sure to specify the AMM12 configuration using the -r option:
&ensp; ./makenemo –m 'auto' –r AMM12 -n 'MY_AMM12'


Step 1: download NEMO => link to User guide
Step 2: compile NEMO    => link to User guide
Step 3: download the AMM12 files: https://gws-access.jasmin.ac.uk/public/nemo/sette_inputs/
Step 4: launch NEMO

Guidance on good practice for running different experiments: Keeping a fresh NEMO copy, copying a reference experiment, using MY_SRC, changing namelist and checking it worked (ocean.output)

## Editing namelist_cfg
The tidal forcing are on by default in the AMM12 namelist_cfg. In this example, the tidal forcing are on and the following tidal constituents were used. 
```
!-----------------------------------------------------------------------
&nam_tide      !   tide parameters                                      (default: OFF)
!-----------------------------------------------------------------------
   ln_tide     = .true.        ! Activate tides
      ln_tide_pot     = .true. !  use tidal potential forcing
   sn_tide_cnames(1)  = 'Q1'   !  name of constituent
   sn_tide_cnames(2)  = 'O1'
   sn_tide_cnames(3)  = 'P1'
   sn_tide_cnames(4)  = 'S1'
   sn_tide_cnames(5)  = 'K1'
   sn_tide_cnames(6)  = '2N2'
   sn_tide_cnames(7)  = 'MU2'
   sn_tide_cnames(8)  = 'N2'
   sn_tide_cnames(9)  = 'NU2'
   sn_tide_cnames(10) = 'M2'
   sn_tide_cnames(11) = 'L2'
   sn_tide_cnames(12) = 'T2'
   sn_tide_cnames(13) = 'S2'
   sn_tide_cnames(14) = 'K2'
   sn_tide_cnames(15) = 'M4'
/
!-----------------------------------------------------------------------
&nambdy        !  unstructured open boundaries                          (default: OFF)
!-----------------------------------------------------------------------
    ln_bdy     = .true.   !  Use unstructured open boundaries
    nb_bdy     =  1       !  number of open boundary sets
    !
    cn_dyn2d     = 'flather'
    nn_dyn2d_dta =  3
    cn_tra       =  'frs'
    nn_tra_dta   =   1 
/
```

To turn the tidal forcing **off**, we need change `ln_tide` and `nn_dyn2d_dta` from `true` to `false` and `3` to `1` in the namelist_cfg respectively.
```
!-----------------------------------------------------------------------
&nam_tide      !   tide parameters                                      (default: OFF)
!-----------------------------------------------------------------------
   ln_tide     = .false.        ! Activate tides
!-----------------------------------------------------------------------
&nambdy        !  unstructured open boundaries                          (default: OFF)
!-----------------------------------------------------------------------
    nn_dyn2d_dta =  1  ! = 0, bdy data are equal to the initial state
                       ! ! = 1, bdy data are read in 'bdydata .nc' files
                       ! ! = 2, use tidal harmonic forcing data from files
                       ! ! = 3, use external data AND tidal harmonic forcing
```

### To make NEMO output a single file
We need to change the `file_definition` in `file_def_nemo-oce.xml` to `one_file`.
```
<?xml version="1.0"?>

    <!--
============================================================================================================
=                                           output files definition                                        =
=                                            Define your own files                                         =
=                                         put the variables you want...                                    =
============================================================================================================
    -->

    <file_definition type="one_file" name="@expname@_@freq@_@startdate@_@enddate@" sync_freq="10d" min_digits="4">
```

Using the same command to run NEMO with 16 processors
```
mpirun -np 16 ./nemo
```

The outputs are here.

```
AMM12_1d_20120102_20120109_grid_T.nc
AMM12_1d_20120102_20120109_grid_U.nc
AMM12_1d_20120102_20120109_grid_V.nc
AMM12_1h_20120102_20120109_shelftb_grid_T.nc
AMM12_1h_20120102_20120109_shelftb_grid_U.nc
AMM12_1h_20120102_20120109_shelftb_grid_V.nc
AMM12_5d_20120102_20120109_grid_T.nc
AMM12_5d_20120102_20120109_grid_U.nc
AMM12_5d_20120102_20120109_grid_V.nc
AMM12_5d_20120102_20120109_grid_W.nc

```

This guide will detail how to activate the diamlr.f90 module and use the outputs to calculate 2D tidal harmonic fields and use these for making Cotidal charts. Further details on the tidal harmonic analysis using multiple-linear-regression analysis can be found in section 12.8 of the NEMO manual.

1. The diamlr.f90 module will activate automatically provided it detects a variable used in file_def and field_def. To perform the analysis for the M2, S2, K1, O1 harmonics the following fields have been chosen within the diamlr_fields definition in context_nemo.xml:
```
<field id="diamlr_r001" field_ref="diamlr_time" expr="sin( __TDE_M2_omega__ * diamlr_time )" enabled=".TRUE."  comment="harmonic:sin:M2" />
        <field id="diamlr_r002" field_ref="diamlr_time" expr="cos( __TDE_M2_omega__ * diamlr_time )" enabled=".TRUE."  comment="harmonic:cos:M2" />
        <field id="diamlr_r003" field_ref="diamlr_time" expr="sin( __TDE_K1_omega__ * diamlr_time )" enabled=".TRUE."  comment="harmonic:sin:K1" />
        <field id="diamlr_r004" field_ref="diamlr_time" expr="cos( __TDE_K1_omega__ * diamlr_time )" enabled=".TRUE."  comment="harmonic:cos:K1" />
        <field id="diamlr_r005" field_ref="diamlr_time" expr="sin( __TDE_S2_omega__ * diamlr_time )" enabled=".TRUE."  comment="harmonic:sin:S2"  />
        <field id="diamlr_r006" field_ref="diamlr_time" expr="cos( __TDE_S2_omega__ * diamlr_time )" enabled=".TRUE."  comment="harmonic:cos:S2"  />
        <field id="diamlr_r007" field_ref="diamlr_time" expr="sin( __TDE_O1_omega__ * diamlr_time )" enabled=".TRUE."  comment="harmonic:sin:O1"  />
        <field id="diamlr_r008" field_ref="diamlr_time" expr="cos( __TDE_O1_omega__ * diamlr_time )" enabled=".TRUE."  comment="harmonic:cos:O1"  />
```
Note in context_nemo.xml you will see the rest of the harmonics are disabled. You can choose constituents as you wish.
Then to output the fields are called within our file_def_nemo-oce.xml:
```
<file_group id="diamlr_files" output_freq="1h" output_level="10" enabled=".TRUE.">
	<file id="file40" name_suffix="_diamlr_grid_T" enabled=".TRUE." />
	  <field_group id="diamlr_fields" group_ref="diamlr_fields" operation="instant" enabled=".TRUE." />
      </file_group> 
```
2. After running AMM12 with these settings you should have output files which look like: `AMM12_1h_20120102_20120109_diamlr_coeffs_grid_*.nc`. These files need post-processing to calculate the regression coefficients which represent the complex components of our tidal constituents. Copy the diamlr.py script into a directory containing your `AMM12_1h_20120102_20120109_diamlr_*.nc` files. You will need both the scalar file and at least one grid_* file. You can run the script using the following command:
```
python diamlr.py --file_scalar="AMM12_1h_20120102_20120109_diamlr_scalar.nc" --file_grid="AMM12_1h_20120102_20120109_diamlr_grid_T.nc"
```
This should output `AMM12_1h_20120102_20120109_diamlr_coeffs_grid_T.nc`.

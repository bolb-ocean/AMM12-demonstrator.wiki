Stage 1 - Creating output files for defined fields.

The simplest way to add diagnostics your output files is to call a field defined in field_def_nemo-oce in the definition of one of your output files in file_def_nemo-oce.xml. This example is covered in our [Turning tide on and off](https://github.com/bolb-ocean/AMM12-hackathon/wiki/Turning-tide-on-and-off) section.
 
You can take this further in two ways. Firstly by defining your own file:
1. First pick or create a file_group that fits your needs. An example for 10 minutes output file is provided:
<br> `<file_group id='oce_10mi' output_freq="10mi" output_level="10" enabled=".TRUE.">`
<br>`</file_group>`
<br> Here output_level refers to the priority of the file output with 0 (high) and 10 (low). output_freq is the frequency that the fields are saved options are "*time_unit". Where * is an integer and time_unit is one of ts (timestep), y, mo, d, h, mi, s. Note combinations can be used; output every 36h could be "1d12h" or "36h".
2. Add your file within the file_group. For the id you can use anything not currently in use. For AMM12 anything above file34 will work. For the name_suffix you can choose anything; it is useful to refer to which grid your fields are defined on. The description  is your choice and will be added to the netcdf attributes e.g.
<br> `<file_group id='oce_10mi' output_freq="10mi" output_level="10" enabled=".TRUE.">`
<br> &nbsp;&nbsp; `<file id='file40' name_suffix="_budget_scalar" enabled=".TRUE." />`
<br>`</file_group>`
3. Add the fields you wish to save. Refer to `field_def_nemo_oce.xml` for what is available. You can do this by adding individual fields using the "field_ref" attribute. e.g. 
<br>`<file_group id='oce_10mi' output_freq="10mi" output_level="10" enabled=".TRUE.">`
<br> &nbsp;&nbsp;  `<file id='file40' name_suffix="_scalar" enabled=".TRUE." />`
<br>  &nbsp;&nbsp;&nbsp;&nbsp;   `<field field_ref="bgtemper" operation="instant" enabled=".TRUE." />`
<br>`</file_group>`
<br>You can also save a full group of files defined in field_def_nemo-oce.xml by defining a field_group and using the group_ref attribute. 
<br>`<file_group id='oce_10mi' output_freq="10mi" output_level="10" enabled=".TRUE.">`
<br> &nbsp;&nbsp;  `<file id='file40' name_suffix="_scalar" enabled=".TRUE." />`
<br>  &nbsp;&nbsp;&nbsp;&nbsp;   `<field_group group_ref="scalar" operation="instant" enabled=".TRUE." />`
<br>`</file_group>`

Stage 2 - Defining fields by calling variables

Generally the diagnostic modules (./src/OCE/DIA) in NEMO will have their output fields preconfigured within the provided field_def_nemo-oce.xml. 






Documentation: 
<br>[XIOS](https://www.nemo-ocean.eu/doc/node75.html)
<br>Section 12 of [NEMO manual](https://zenodo.org/records/14515373)

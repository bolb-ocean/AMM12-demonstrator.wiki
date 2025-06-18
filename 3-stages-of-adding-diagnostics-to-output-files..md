Stage 1 - Creating output files for defined fields.

The simplest way to add diagnostics your output files is to call a field defined in field_def_nemo-oce in the definition of one of your output files in file_def_nemo-oce.xml. This example is covered in our [Turning tide on andoff](https://github.com/bolb-ocean/AMM12-hackathon/wiki/Turning-tide-on-and-off) section.
 
You can take this further in two ways. Firstly by defining your own file:
1. First pick or create a file_group that fits your needs. An example for 10 minutes output file is provided:
`<file_group id='oce_10mi' output_freq="10mi" output_level="10" enabled=".TRUE.">`
`</file_group>`
<br> Here output_level refers to the priority of the file output with 0 (high) and 10 (low). output_freq is the frequency that the fields are saved options are "*time_unit". Where * is an integer and time_unit is one of ts (timestep), y, mo, d, h, mi, s. Note combinations can be used; output every 36h could be "1d12h" or "36h".
2. 








Documentation: 
[XIOS](https://www.nemo-ocean.eu/doc/node75.html)
Section 12 of [NEMO manual](https://zenodo.org/records/14515373)

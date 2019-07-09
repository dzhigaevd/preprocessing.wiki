# Importing a scan

## Creating a scan object

### Input parameters

First, data input routing is needed. You need to specify the full path of the general data folder.   
**Example:** `input_param.pre_path_data = '/Documents/data/raw/sample1'`  
For NanoMAX specifically, specifying the path to the master file containing the meta data of all the scans could be useful.  
**Example:** `input_param.master_file_nanomax = '/Documents/data/raw/sample1/sample1.h5'`

Specify which beamline you worked with. Allowed values are '34IDC' (APS), 'NanoMAX' (MAX IV), 'P10' (PETRAIII) or 34IDC (APS)  
**Example:** `input_param.beamline_id = 'nanomax'`

Other:  
`input_param.sample_name = 'Sample1'`  
`input_param.scan_number = 62`

Experiment parameters 

For further advanced imports, roi/crop

### Creation
After adding the meta data to the input parameters, a `Scan` object can be created. To read data, `create_path` and `read_xxxx` is needed.    

``` matlab
scan_d = Scan(input_param); % creates a Scan object

scan_d.create_path(input_param.pre_path_data);
scan_d.read_nanomax_merlin;
```


## Save a scan object
To not have to import a scan every time, you can save the data to a .mat-file.

``` matlab
input_param.save_folder = '/Documents/data/analysis/sample1'    
input_param.save_formats = 'mat';  

mkdir(input_param.save_folder);

```
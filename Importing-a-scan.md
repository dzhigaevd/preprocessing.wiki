# Importing a scan

## Creating a scan object

### Input parameters

#### Data routing 
You need to specify the full path of the general data folder.   
_Example:_ `input_param.pre_path_data = '/Documents/data/raw/sample1'`  

For NanoMAX specifically, specifying the path to the master file containing the meta data of all the scans could be useful.  
_Example:_ `input_param.master_file_nanomax = '/Documents/data/raw/sample1/sample1.h5'`

#### Experiment parameters

Specify which beamline you worked with. Allowed values are '34IDC' (APS), 'NanoMAX' (MAX IV), 'P10' (PETRAIII) or 34IDC (APS)  
_Example:_ `input_param.beamline_id = 'nanomax'`

for read_nanomax_merlin, crop flag needs to be specified.
`input_param.crop_flag         = 0;`

Specify what type of detector the data is from
_Example:_ `input_param.detector_id = 'merlin'`

Other:  
`input_param.sample_name = 'Sample1'`  
`input_param.scan_number = 62`

Experiment parameters 

For further advanced imports, roi/crop

### Creation
After adding the meta data to the input parameters, a `Scan` object can be created. To read data, `create_path` and `read_xxxx` is needed.    

``` matlab
scan = Scan(input_param); % creates a Scan object

scan.create_path(input_param.pre_path_data);
scan.read_nanomax_merlin;
```

## Saving a scan object
To not have to import a scan every time you use it, you can save the data to a .mat-file. 

If you haven't created a `Scan` object yet:   
Add to the input parameters the path to the folder you want to save in and what format to save to. Then, create the object and save. 

``` matlab
input_param.save_folder = '/Documents/data/analysis/sample1'    
input_param.save_formats = 'mat';  
input_param.save_diff = 0;

mkdir(input_param.save_folder);

scan.save_data;
```

If you already have a created `Scan` object:
Add the needed parameters to the meta data manually and then save.
``` matlab
scan.data_meta.save_folder = fullfile(user_path,'data/analysis/sample_GaSb_W');
scan.data_meta.save_formats = 'mat';
scan.data_meta.save_diff = 0;
    
mkdir(scan.data_meta.save_folder);

scan.save_data;
```
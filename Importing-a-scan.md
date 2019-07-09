# Importing a scan

## Creating a scan object

### Input parameters

#### Data routing
The first input parameters to adjust are the data routing parameters.  

* `pre_path_data`  
Specify the full path of the general data folder.   
_Example:_ `input_param.pre_path_data = '/Users/username/Documents/data/raw/sample1'`  
* `master_file_nanomax`  
For NanoMAX specifically, specifying the path to the master file can be useful. The master file is the .h5-file that contains the general meta data. The scan specific meta data and the data itself is saved in an .hdf5-file for each scan.  
_Example:_ `input_param.master_file_nanomax = '/Users/username/Documents/data/raw/sample1/sample1.h5'`

#### Experiment parameters
After the data routing, add the experiment parameters. The following experiment parameters are required:

* `beamline_id`  
Specify the type of beamline used. Allowed values are '34IDC' (APS), 'NanoMAX' (MAX IV), 'P10' (PETRAIII) or 34IDC (APS).  
_Example:_ `input_param.beamline_id = 'nanomax'`
* `detector_id`  
Specify the type of detector used. Allowed values are 'merlin' (NanoMAX) and 'xspress3' (NanoMAX).  
_Example:_ `input_param.beamline_id = 'merlin'`
* `crop_flag`  
Specify if the data has been cropped (= 1) or not (= 0). Needed for `read_nanomax_merlin`.  
_Example:_ `input_param.crop_flag = 0`

Other useful experiment parameters could be: 
* `sample_name`  
_Example:_ `input_param.sample_name = 'Sample1'`  
* `scan_number`   
_Example:_ `input_param.scan_number = 62`
* Beamline specific parameters:  
_Example:_   
``` matlab
% NanoMAX
input_param.nanomax.radius          = 0.4; % [m]
input_param.nanomax.delta           = 0.5092; % [deg] rotation of detector around horizontal axis of the sample
input_param.nanomax.gamma           = 33; % [deg] rotation of detector around vertical axis of the sample
input_param.nanomax.detector_pitch  = 55e-6; % [m]
input_param.nanomax.wavelength      = 15000; % [eV]

input_param.nanomax.direct_beam     = [125,275]; % [h,v]
```

#### Advanced parameters
_Example:_ 
``` matlab
input_param.crop_flag         = 1;

input_param.start_row         = 39;
input_param.end_row           = 83;
input_param.start_column      = 21;
input_param.end_column        = 194;

input_param.roi               = [1,inf,1,inf];
```

### Creation
After adding the meta data to the input parameters, a `Scan` object can be created. In this example, the data is read with the read_nanomax_merlin function. For more alternatives, check out [Scan (Definition)](https://github.com/DzhigaevD/nanomax_preprocessing/wiki/Scan-(Definition)).

_Example:_
``` matlab
scan = Scan(input_param); % creates a Scan object

scan.create_path(input_param.pre_path_data);
scan.read_nanomax_merlin;
```

## Saving a scan object
To not have to import a scan every time you use it, you can save the data to a .mat-file. 

If you haven't created a `Scan` object yet:   
Add to the input parameters the path to the folder you want to save in and what format to save to. Then, create the object and save.   

_Example:_
``` matlab
input_param.save_folder = '/Documents/data/analysis/sample1'    
input_param.save_formats = 'mat';  
input_param.save_diff = 0;

mkdir(input_param.save_folder);

scan.save_data;
```

If you already have a created `Scan` object:  
Add the needed parameters to the meta data manually and then save.  

_Example:_
``` matlab
scan.data_meta.save_folder = fullfile(user_path,'data/analysis/sample_GaSb_W');
scan.data_meta.save_formats = 'mat';
scan.data_meta.save_diff = 0;
    
mkdir(scan.data_meta.save_folder);

scan.save_data;
```
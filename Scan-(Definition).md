# Scan (Definition)
`Scan.m` is the file that defines the class `Scan`. 

## Properties

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `data` | | | |
| `data_raw` | | | |
| `mask` | | | |
| `crop_flag` | | | |
| `white_field` | | | |
| `dark_field` | | | |
|  | | | |
|  | | | |
|  | | | |

`data_max` 

**Title**    
* `data` contains the data from a scan. This property will be updated after corrections. 

* `data_raw` contains the raw data from a scan. This property will **never** be updated or changed.
    

**Title**

* 

* `data_min`

* `data_average` contains the averaged data. Averaging can be done with the function `average`.

* `data_binned` contains the binned data. Binning can be done with the function `bin2D`.

* `data_crop`

* `data_3d` contains the prepared 3d data, done by using the function 'prepare_3d'. 

* `data_integral` contains the integrated data. Integration can be done with the function `integrate`.
 
**Title**       
* `data_meta` contains the meta data. The meta data is saved when importing the scan for the first time.  

* `STXMmap`


## Functions

#### `reset` resets all the data of the object to its initial state. 

### Reading
#### `read_tif` loads the data from a .tif-file. 

#### `read_nanomax_merlin` loads the data from the Merlin detector (specific for NanoMAX).

#### `read_nanomax_xspress3` loads the data from the XSPRESS3 detector (specific for NanoMAX).

#### `read_beam_current` loads the data about the beam current (implemented for only NanoMAX).

#### `read_mask` reads data from the created mask. 

#### `read_dark_field`

#### `read_white_field`


### Processing
#### `average` averages the data. 
 
#### `maximize`

#### `minimize`

#### `integrate` integrates the data.

#### `prepare_3d` creates 3d-data

#### `create_mask`
 
#### `combine`

#### `flip('lr') `

#### `bin2D(binning_size) `

### Correction
#### `correct_dark_field`

#### `normalize_exposure`

#### `correct_white_field`

#### `correct_low_cutoff`

#### `correct_mask`

#### `correct_mask_nanomax`

#### `correct_hot_pixel(100,30,0)`

#### `correct_flux` corrects the errors in the data due to varying photon flux. Updates the value of the property `data`.

#### `correct_alignment`   
Aligns the data. Calculates with cross correlation a vector describing the shift      
**Syntax:** `scan.correct_alignment(Ix, Iy, direction)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `Ix` | Array | | ![REQUIRED_ICON](https://img.shields.io/badge/Required-RED.svg) Interval in x-direction. |
| `Iy` | Array | | ![REQUIRED_ICON](https://img.shields.io/badge/Required-RED.svg) Interval in x-direction. |
| `direction` | String | |![REQUIRED_ICON](https://img.shields.io/badge/Required-RED.svg) Alignment direction. |


### Reconstruction -> plan OOP realisation
#### `PHASOR_GUI

### Visualisation/plotting
#### `show_3d`

#### `show_data_scroll('log')`

#### `show_data_single('log',1)`

#### `show_data_average`  
Shows the averaged data.  
_Syntax:_ `obj.show_data_average(scale)` 


#### `show_data_sum`

#### `show_data_max`

#### `show_data_min`

#### `show_data_integral`
Shows the integrated data.  
**Syntax:** `scan.show_data_integral(scale)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `scale` | String | |  |

#### `show_dark_field`

#### `show_white_field`

#### `show_scanmap` 
Shows a map of the scan from the integrated data.  
**Syntax:** `scan.show_scanmap(coord)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `coord` | Array | | Scan coordinates in microns. Adding `coord` as an input will adjust the axes accordingly. The tick spacing is 10 microns as a default.|


### Output
#### `save_gif` 
Saves a gif animation of the data, one frame for each entry (3rd dim of `data`) in the scan.  
**Syntax:** `scan.save_gif` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `` | | |  |

#### `save_mask`
Description.  
**Syntax:** `scan.save_mask` 

#### `save_data`
Saves the data. The data format is specified by the meta data `data_meta.save_formats` and is by default a .mat-file. The file is saved in the path specified by the meta data `data_meta.save_folder`. The file name is constructed by the meta data `data_meta.sample_name`, `data_meta.scan_number` and `data_meta.detector_id` (_example:_ `Sample1_62_merlin.mat`)    
**Syntax:** `scan.save_data(user_name)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `user_name` | String | |  |
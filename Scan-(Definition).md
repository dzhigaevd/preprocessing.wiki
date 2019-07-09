# Scan (Definition)
`Scan.m` is the file that defines the class `Scan`. 

## Properties

| Param | Type | Default | Description | Correlating function |
:--- | :--- | :---: | :--- | :---
| `data` | Matrix | | Contains the data from a scan. This property is updated when running correction functions. |
| `data_raw` | Matrix | | Contains the raw data from a scan. This property is **never** edited.|
| `data_meta`  | 1x1 struct | | Contains the meta data. The meta data is saved when importing the scan for the first time. | |

| Param | Type | Default | Description | Correlating function |
:--- | :--- | :---: | :--- | :---
| `mask` | | | | |
| `crop_flag` | Int | | | |
| `white_field` | | | | |
| `dark_field` | | | | |
| `STXMmap`  | | | | |

| Param | Type | Default | Description | Correlating function |
:--- | :--- | :---: | :--- | :---
| `data_max`  | | | | |
| `data_min`  | | | | |
| `data_average` | Matrix | | Contains the averaged data. | [`average`](#average), [`show_data_average`](#show_data_average) |
| `data_binned`  | Matrix | | Contains the binned data.  | [`bin2D`](#bin2D)|
| `data_crop`  | Matrix | | |
| `data_3d`  | | | Contains 3-dimensional data | [`prepare3d`](#prepare3d)|
| `data_integral`  | | | Contains the integrated data. | [`integrate`](#integrate), [`show_data_integral`](#show_data_integral)  |

## Functions

#### `reset` resets all the data of the object to its initial state. 

### Reading
#### `read_tif`   
loads the data from a .tif-file. 

#### `read_nanomax_merlin` 
 loads the data from the Merlin detector (specific for NanoMAX).

#### `read_nanomax_xspress3` 
 loads the data from the XSPRESS3 detector (specific for NanoMAX).

#### `read_beam_current`  
 loads the data about the beam current (implemented for only NanoMAX).

#### `read_mask` 
reads data from the created mask. 

#### `read_dark_field`  

#### `read_white_field`  


### Processing
#### `average`   
averages the data. 
 
#### `maximize`

#### `minimize`

#### `integrate`   
integrates the data.

#### `prepare_3d`   
prepares 3d-data

#### `create_mask` 
 
#### `combine`  

#### `flip('lr')`  

#### `bin2D`  

### Correction
#### `correct_dark_field`  
Description.  
**Syntax:** `scan.correct_dark_field`  

#### `normalize_exposure`  
Description.  
**Syntax:** `scan.normalize_exposure`  

#### `correct_white_field`
Description.  
**Syntax:** `scan.correct_white_field`  

#### `correct_low_cutoff`
Description.  
**Syntax:** `scan.low_cutoff`  

#### `correct_mask`
Description.  
**Syntax:** `scan.correct_mask`  

#### `correct_mask_nanomax`
Description.  
**Syntax:** `scan.correct_mask_nanomax`  

#### `correct_hot_pixel`
Description.  
**Syntax:** `scan.correct_hot_pixel(x,y,interpolate)`  

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `x` | Int | |  |
| `y` | Int | |  |
| `interpolate` | | |  |

#### `correct_flux`  
corrects the errors in the data due to varying photon flux. Updates the value of the property `data`.  
**Syntax:** `scan.correct_flux`

#### `correct_alignment`   
Aligns the data. Calculates with cross correlation a vector describing the shift      
**Syntax:** `scan.correct_alignment(Ix, Iy, direction)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `Ix` | Array | | ![REQUIRED_ICON](https://img.shields.io/badge/Required-RED.svg) Interval in x-direction. |
| `Iy` | Array | | ![REQUIRED_ICON](https://img.shields.io/badge/Required-RED.svg) Interval in x-direction. |
| `direction` | String | |![REQUIRED_ICON](https://img.shields.io/badge/Required-RED.svg) Alignment direction. |

### Visualisation/plotting
#### `show_3d`  
Description.  
**Syntax:** `scan.show_3d(isoVal)`  

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `isoVal` | String | |  |

#### `show_data_scroll`  
Description.  
**Syntax:** `scan.show_data_scroll(scale, max_val)`  

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `scale` | String | |  |
| `max_val` | Int | |  |

#### `show_data_single`  
Description.  
**Syntax:** `scan.show_data_single(scale, index)`  

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `scale` | String | |  |
| `index` | Int | |  |

#### `show_data_average`  
Shows the averaged data.  
_Syntax:_ `obj.show_data_average(scale)` 

#### `show_data_max`

#### `show_data_min`

#### `show_data_integral`
Shows the integrated data.  
**Syntax:** `scan.show_data_integral(scale)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `scale` | String | |  |

#### `show_dark_field`  
Description
**Syntax:** `scan.show_dark_field` 

#### `show_white_field`  
**Syntax:** `scan.show_white_field` 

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
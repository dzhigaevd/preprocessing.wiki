# Scan (Definition)
`Scan.m` is the file that defines the class `Scan`. 

## Properties

| Param | Type | Default | Description | Correlating function |
:--- | :--- | :--- | :--- | :---
| `data` | Matrix | | Contains the data from a scan. This property is updated when running correction functions. |
| `data_raw` | Matrix | | Contains the raw data from a scan. This property is **never** edited.|
| `data_meta`  | 1x1 struct | | Contains the meta data. The meta data is saved when importing the scan for the first time. | |

| Param | Type | Default | Description | Correlating function |
:--- | :--- | :--- | :--- | :---
| `mask` | | | Contains the mask | [`read_mask`](#read_mask), [`create_mask`](#create_mask), [`save_mask`](#save_mask), [`correct_mask`](#correct_mask) |
| `crop_flag` | Logical | | Describes whether the data has been cropped (=1) or not (=0).  |  [`crop `](#crop) |
| `white_field` | | | Contains the white field | [`read_white_field`](#read_white_field), [`correct_white_field`](#correct_white_field), [`show_white_field`](#show_white_field)|
| `dark_field` | | | Contains the dark field | [`read_dark_field`](#read_dark_field), [`correct_dark_field`](#correct_dark_field), [`show_dark_field`](#show_dark_field) |
| `STXMmap`  | | | | |

| Param | Type | Default | Description | Correlating function |
:--- | :--- | :--- | :--- | :---
| `data_max`  | Array | | | [`maximize`](#maximize), [`show_data_max`](#show_data_max) |
| `data_min`  | Array | | | [`minimize`](#minimize), [`show_data_min`](#show_data_min) |
| `data_average` | Matrix | | Contains the averaged data. | [`average`](#average), [`show_data_average`](#show_data_average) |
| `data_binned`  | Matrix | | Contains the binned data.  | [`bin2D`](#bin2D)|
| `data_crop`  | Matrix | Contains the cropped data. | [`crop `](#crop) |
| `data_3d`  | | | Contains 3-dimensional data | [`prepare3d`](#prepare3d)|
| `data_integral`  | Matrix | | Contains the integrated data. | [`integrate`](#integrate), [`show_data_integral`](#show_data_integral)  |

## Functions

### Reading
#### `read_tif`   
Loads the data from a .tif-file.  
**Syntax:** `scan.read_tif`  

#### `read_nanomax_merlin` 
Loads the data from the Merlin detector (specific for NanoMAX).  
**Syntax:** `scan.read_nanomax_merlin`  

#### `read_nanomax_xspress3` 
Loads the data from the XSPRESS3 detector (specific for NanoMAX).  
**Syntax:** `scan.read_nanomax_merlin`  

#### `read_beam_current`  
Loads the data about the beam current (implemented for only NanoMAX).  
**Syntax:** `scan.read_beam_current`  

#### `read_mask`  
Loads a mask into the `mask` property from the path specified in the meta data `data_meta.mask_path`. The mask file can be either a .mat-file or a .tif-file.  
**Syntax:** `scan.read_mask`  

#### `read_dark_field`  
Loads a dark field into the `dark_field` property from the path specified in the meta data `data_meta.dark_field_path`. The dark field file can be either a .mat-file or a .tif-file.     
**Syntax:** `scan.read_dark_field`  

#### `read_white_field`  
Loads a white field into the `white_field` property from the path specified in the meta data `data_meta.white_field_path`.  The white field file can be either a .mat-file or a .tif-file.   
**Syntax:** `scan.read_white_field`    

#### `create_path`  
Description.  
**Syntax:** `scan.create_path(path)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `path` | String | |  | 

***

### Processing
#### `average`   
Averages the data.  
**Syntax:** `scan.average(dimsAverage)`  

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `dimsAverage` | Array | |  | 
 
#### `maximize`  
Description.  
**Syntax:** `scan.maximize` 

#### `minimize`  
Description.  
**Syntax:** `scan.minimize` 

#### `integrate`   
integrates the data.  
**Syntax:** `scan.integrate(dimsIntegrate)`  

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `dimsIntegrate` | Array | |  | 

#### `prepare_3d`   
prepares 3d-data.   
**Syntax:** `scan.prepare_3d` 

#### `create_mask`  
Creates a mask.  
**Syntax:** `scan.create_mask(dim)`  

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `dim` | | |  |  
 
#### `combine`  
Description.  
**Syntax:** `scan.combine`   

#### `flip`
Flips the data.  
**Syntax:** `scan.flip(dim)`  

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `dim` | String | | 'lr' |    

#### `bin2D`  
Binning.  
**Syntax:** `scan.bin2D(binning_size)`  

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `binning_size` | | |  |      

#### `crop`  
Description.  
**Syntax:** `scan.crop`  

#### `ndimCOM`  
Description.  
**Syntax:** `[COM] = scan.ndimCOM(IN,type)`  

***

### Correction
#### `reset`  
Resets the object to its initial state.    
**Syntax:** `scan.reset(property)`

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `property` | String | | Sets what property you want to reset. `hard` implies a hard reset, meaning everything except data_raw and data_meta. Leaving it empty resets everything except data, data_raw and data_meta. |

#### `normalize_exposure`  
Description.  
**Syntax:** `scan.normalize_exposure` 

#### `correct_dark_field`  
Description.  
**Syntax:** `scan.correct_dark_field`   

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

***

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
**Syntax:** `handles = scan.show_data_single(scale, index)`  

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `scale` | String | |  |
| `index` | Int | |  |
| `handles` | Int | |  |

#### `show_data_average`  
Shows the averaged data.  
_Syntax:_ `handles = scan.show_data_average(scale)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `handles` | | |  |

#### `show_data_max`
Description.  
**Syntax:** `scan.show_data_max` 

#### `show_data_min`
Description.  
**Syntax:** `scan.show_data_min` 

#### `show_data_integral`
Shows the integrated data.  
**Syntax:** `handles = scan.show_data_integral(scale)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `scale` | String | |  |

#### `show_dark_field`  
Shows the dark field. The dark field is imported with the function `read_dark_field`.  
**Syntax:** `scan.show_dark_field` 

#### `show_white_field`  
Shows the white field. The white field is imported with the function `read_white_field`.
**Syntax:** `scan.show_white_field` 

#### `show_fluorescence`  
Description.
**Syntax:** `scan.show_fluorescence` 

#### `show_scanmap` 
Shows a map of the scan from the integrated data.  
**Syntax:** `scan.show_scanmap(coord)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `coord` | Array | | Scan coordinates in microns. Adding `coord` as an input will adjust the axes accordingly. The tick spacing is 10 microns as a default.|

#### `scan.showScanSTXMLive`  
Description.  
**Syntax:** `handles = scan.showScanSTXMLive(mode)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `handles` | | |  |

#### `showScanCOM`  
Description.  
**Syntax:** `handles = scan.showScanCOM(mode)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `mode` | | |  |
| `handles` | | |  |

***

### Output
#### `save_gif` 
Saves a gif animation of the data, one frame for each entry (3rd dim of `data`) in the scan.  
**Syntax:** `scan.save_gif(user_name)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `user_name` | | |  |

#### `save_mask`
Description.  
**Syntax:** `scan.save_mask` 

#### `save_data`
Saves the data. The data format is specified by the meta data `data_meta.save_formats` and is by default a .mat-file. The file is saved in the path specified by the meta data `data_meta.save_folder`. The file name is constructed by the meta data `data_meta.sample_name`, `data_meta.scan_number` and `data_meta.detector_id` (_example:_ `Sample1_62_merlin.mat`)    
**Syntax:** `scan.save_data(user_name)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `user_name` | String | |  |
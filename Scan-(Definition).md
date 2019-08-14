# Scan (Definition)
`Scan.m` is the file that defines the class `Scan`. 

## Contents

* [Contents](#Contents)
* [Properties](#Properties)
   * [Main properties](#Main-properties)
   * [Masks](#Masks)
   * [Secondary data](#Secondary-data)
* [Functions](#Functions)
   * [Title](#Title)
   * [Reading](#Reading)
     * [`read_tif`](#read_tif), [`read_nanomax_merlin`](#read_nanomax_merlin), [`read_nanomax_xspress3`](#read_nanomax_xspress3), [`read_nanomax_pil100k`](#read_nanomax_pil100k), [`read_beam_current`](#read_beam_current), [`read_mask`](#read_mask), [`read_dark_field`](#read_dark_field), [`read_white_field`](#read_white_field)
   * [Processing](#Processing)
     * [`average`](#average)
     * [`integrate`](#integrate)
     * [`maximize`](#maximize)
     * [`minimize`](#minimize)
     * [`prepare_3d`](#prepare_3d)
     * [`create_mask`](#create_mask)
     * [`combine`](#combine)
     * [`flip`](#flip)
     * [`bin2D`](#bin2D)
     * [`crop`](#crop)
     * [`ndimCOM`](#ndimCOM)
   * [Correction](#Correction)
     * [`normalize_exposure`](#normalize_exposure)
     * [`correct_dark_field`](#correct_dark_field)
     * [`correct_white_field`](#correct_white_field)
     * [`correct_low_cutoff`](#correct_low_cutoff)
     * [`correct_mask`](#correct_mask)
     * [`correct_mask_nanomax`](#correct_mask_nanomax)
     * [`correct_hot_pixel`](#correct_hot_pixel)
     * [`correct_flux`](#correct_flux)
     * [`calculate_drift_shift`](#calculate_drift_shift)
     * [`drift_align `](#drift_align)
     * [`cut`](#cut)
   * [Visualisation](#Visualisation)
     * [`show_3d`](#show_3d)
     * [`show_data_scroll`](#show_data_scroll)
     * [`show_data_single`](#show_data_single)
     * [`show_data_average`](#show_data_average)
     * [`show_data_max`](#show_data_max)
     * [`show_data_min`](#show_data_min)
     * [`show_data_integral`](#show_data_integral)
     * [`show_dark_field`](#show_dark_field)
     * [`show_white_field`](#show_white_field)
     * [`show_fluorescence`](#show_fluorescence)
     * [`show_scanmap`](#show_scanmap)
   * [Output](#Output)
     * [`save_data`](#save_data)
     * [`save_gif`](#save_gif)
     * [`save_mask`](#save_mask)

## Properties

### Main properties
| Param | Type | Default | Description | Correlating function |
:--- | :--- | :--- | :--- | :---
| `data` | Matrix | | Contains the data from a scan. This property is updated when running correction functions. |
| `data_raw` | Matrix | | Contains the raw data from a scan. This property is **never** edited.|
| `data_meta`  | 1x1 struct | | Contains the meta data. The meta data is saved when importing the scan for the first time. | 
| `log` | String | | Contains a log of applied corrections. This property is updated when running correction functions. | |

### Masks
| Param | Type | Default | Description | Correlating function |
:--- | :--- | :--- | :--- | :---
| `mask` | | | Contains the mask | [`read_mask`](#read_mask), [`create_mask`](#create_mask), [`save_mask`](#save_mask), [`correct_mask`](#correct_mask) |
| `crop_flag` | Logical | | Describes whether the data has been cropped (=1) or not (=0).  |  [`crop`](#crop) |
| `white_field` | | | Contains the white field | [`read_white_field`](#read_white_field), [`correct_white_field`](#correct_white_field), [`show_white_field`](#show_white_field)|
| `dark_field` | | | Contains the dark field | [`read_dark_field`](#read_dark_field), [`correct_dark_field`](#correct_dark_field), [`show_dark_field`](#show_dark_field) |
| `STXMmap`  | | | | |

### Secondary data
| Param | Type | Default | Description | Correlating function |
:--- | :--- | :--- | :--- | :---
| `data_max`  | Array | | | [`maximize`](#maximize), [`show_data_max`](#show_data_max) |
| `data_min`  | Array | | | [`minimize`](#minimize), [`show_data_min`](#show_data_min) |
| `data_average` | Matrix | | Contains the averaged data. | [`average`](#average), [`show_data_average`](#show_data_average) |
| `data_binned`  | Matrix | | Contains the binned data.  | [`bin2D`](#bin2D)|
| `data_crop`  | Matrix || Contains the cropped data. | [`crop `](#crop) |
| `data_3d`  | | | Contains 3-dimensional data | [`prepare3d`](#prepare3d)|
| `data_integral`  | Matrix | | Contains the integrated data. | [`integrate`](#integrate), [`show_data_integral`](#show_data_integral)  |

## Functions

### Title
#### `reset`  
Resets the object to an initial state.    
**Syntax:** `scan.reset(property)`

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `property` | String | | Sets what property you want to reset. As a default, only the secondary data is reset. `hard` implies a hard reset, meaning `data` will be reset as well and the scan will be just as imported. |

#### `create_path`  
Creates the path.  
**Syntax:** `scan.create_path(path)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `path` | String | | | 
***

### Reading
#### `read_tif`   
Loads data from a .tif-file.  
**Syntax:** `scan.read_tif`  

#### `read_nanomax_merlin` 
Loads the detector data from the Merlin detector (specific for NanoMAX).  
**Syntax:** `scan.read_nanomax_merlin`  

#### `read_nanomax_xspress3` 
Loads the detector data from the XSPRESS3 detector (specific for NanoMAX).  
**Syntax:** `scan.read_nanomax_xpress3`  

#### `read_nanomax_pil100k` 
Loads the detector data from the Pilatus detector (specific for NanoMAX).  
**Syntax:** `scan.read_nanomax_pil100k`  

#### `read_beam_current`  
Loads the data about the beam current (implemented for only NanoMAX).  
**Syntax:** `scan.read_beam_current`  

#### `read_mask`  
Loads a mask into the `mask` property from the path specified in the meta data `data_meta.mask_path`. The mask file can be either a .mat-file or a .tif-file.  
**Syntax:** `scan.read_mask`  

#### `read_dark_field`  
Loads a dark field into the `dark_field` property from the path specified in the meta data `data_meta.dark_field_path`. The dark field file can be either a .mat-file or a .tif-file. The dark field is the detector image with no beam. It should be completely black if perfect.      
**Syntax:** `scan.read_dark_field`  

#### `read_white_field`  
Loads a white field into the `white_field` property from the path specified in the meta data `data_meta.white_field_path`.  The white field file can be either a .mat-file or a .tif-file. The white field is the detector image when everything scatters. It should be completely white if perfect.   
**Syntax:** `scan.read_white_field`    
***

### Processing
#### `average`   
Averages the data in the specified dimension. The averaged data will be saved in the secondary data property `data_average`.  
**Syntax:** `scan.average(dimsAverage)`  

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `dimsAverage` | Array | | Specifies what dimensions that will be averaged. | 

#### `integrate`   
Integrates the data in the specified dimension. The integrated data will be saved in the secondary data property `data_integral`.  
**Syntax:** `scan.integrate(dimsIntegrate)`  

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `dimsIntegrate` | Array | | Specifies what dimensions that will be integrated. | 
 
#### `maximize`  
Calculates the maximum value of each frame and saves it in the secondary data property `data_max`.  
**Syntax:** `scan.maximize` 

#### `minimize`  
Calculates the minimum value of each frame and saves it in the secondary data property `data_min`.  
**Syntax:** `scan.minimize` 

#### `prepare_3d`   
Prepares 3d-data.   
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
| `dim` | String | | Sets if the data is supposed to be flipped left-right (`dim = 'lr'`) or up-down (`dim = 'ud'`) |    

#### `bin2D`  
Bins the data in 2D which reduces the total amount of pixels. For example, if `binning_size` is set to two, a square of 2x2 pixels will be integrated into one. The resulting detector image will have reduced in size by four.   
**Syntax:** `scan.bin2D(binning_size)`  

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `binning_size` | | | Specifies the size of the cluster that will be integrated into one. |      

#### `crop`  
Description.  
**Syntax:** `scan.crop`  

#### `ndimCOM`  
Description.  
**Syntax:** `[COM] = scan.ndimCOM(IN,type)`  

***

### Correction
#### `normalize_exposure`  
Description.  
**Syntax:** `scan.normalize_exposure` 

#### `correct_dark_field`  
Corrects the data according to the dark field mask.  
**Syntax:** `scan.correct_dark_field`   

#### `correct_white_field`
Corrects the data according to the white field mask.  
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
Corrects the errors in the data due to varying photon flux. Updates the value of the property `data`.  
**Syntax:** `scan.correct_flux`

#### `calculate_shift_drift`   
Corrects the errors in the data due to drift, meaning the data will be aligned. Calculates with cross correlation a vector describing the shift.      
**Syntax:** `shift = scan.calculate_drift_shift(Ix, Iy, direction)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `shift` | Array | | Shift vector.  |
| `Ix` | Array | | ![REQUIRED_ICON](https://img.shields.io/badge/Required-RED.svg) Describes what columns that are supposed to be aligned. |
| `Iy` | Array | | ![REQUIRED_ICON](https://img.shields.io/badge/Required-RED.svg) Describes what columns that are supposed to be aligned. |
| `direction` | String | |![REQUIRED_ICON](https://img.shields.io/badge/Required-RED.svg) Alignment direction. |

#### `drift_align`   
Corrects the errors in the data due to drift, meaning the data will be aligned. Calculates with cross correlation a vector describing the shift.      
**Syntax:** `scan.drift_align(direction, shift, Ix, Iy)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `direction` | String | |![REQUIRED_ICON](https://img.shields.io/badge/Required-RED.svg) Alignment direction. |
| `shift` | Array | | Shift vector. If set, it will align the data according to that shift vector and not calculate the shift. |
| `Ix` | Array | | Interval in x-direction. If set, only those columns of the scan will be aligned. |
| `Iy` | Array | | Interval in y-direction. If set, only those rows of the scan will be aligned. |

#### `cut`   
Truncates the data corresponding to mask. The mask should be a matrix with the size of the scan map and the value should be set to -1 for each pixel that is supposed to be removed.    
**Syntax:** `scan.cut(cut_pixels, direction)` 

| Param | Type | Default | Description |
:--- | :--- | :--- | :---
| `cut_pixels` | Matrix | | ![REQUIRED_ICON](https://img.shields.io/badge/Required-RED.svg) Mask that specifies what should be cut. |
| `direction` | Matrix | | ![REQUIRED_ICON](https://img.shields.io/badge/Required-RED.svg) Direction that describes if rows (`direction = 'x') or columns (`direction = 'y') are cut. |

***

### Visualisation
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
| `scale` | String | | lin or log |

#### `show_dark_field`  
Shows the dark field. The dark field is imported with the function `read_dark_field`.  
**Syntax:** `scan.show_dark_field` 

#### `show_white_field`  
Shows the white field. The white field is imported with the function `read_white_field`.
**Syntax:** `scan.show_white_field` 

#### `show_fluorescence`  
Shows the fluorescence spectrum.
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
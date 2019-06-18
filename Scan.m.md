# Scan.m
Select beamline you worked with. Allowed values are '34IDC' (APS), 'NanoMAX' (MAX IV), 'P10' (PETRAIII)
input_param.beamline_id


 % or 34IDC (APS)

## Functions

### Reading
scan.read_tif 

scan.read_mask

scan.read_dark_field

scan.read_white_field


### Processing
scan.average
 
scan.maximize

scan.minimize

scan.integrate

scan.prepare_3d

scan.create_mask
 
scan.combine

scan.flip('lr') 

scan.bin2D(binning_size) 

### Correction
scan.correct_dark_field

scan.normalize_exposure

scan.correct_white_field

scan.correct_low_cutoff

scan.correct_mask

scan.correct_mask_nanomax

scan.correct_hot_pixel(100,30,0)


### Reconstruction -> plan OOP realisation
PHASOR_GUI

### Visualisation/plotting
scan.show_3d

scan.show_data_scroll('log')

scan.show_data_single('log',1)

scan.show_data_average

scan.show_data_sum

scan.show_data_max

scan.show_data_min

scan.show_data_integral

scan.show_dark_field

scan.show_white_field

### Output
scan.save_gif

scan.save_mask

scan.save_data
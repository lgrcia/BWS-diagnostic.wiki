## Algorithm *parameters.cfg* file

The algorithm relies on the parameter file `data/parameters.cfg`. This file is essential as it allows to adjust the parameters and avoid many processing errors.

Here is its content description :

### [LabView output]

##### Naming 
- `data_SA`  *string* : Name of the OPS A data in the LabView application
- `data_SB`  *string* : Name of the OPS B data array in the LabView application
- `data_PD` *string* :  Name of the photodiode data array in the LabView application
- `automatic_ranging` *string* : Name of the data array in the LabView application defining where are located the IN and OUT scan

### [OPS processing parameters]
##### OPS 
- `sampling_frequency` *float* :  sampling frquency of the Picoscope acquisition
- `prominence` *float* : Minimal peak prominance to be detected on a **normalised signal** (used in the peak detection algorithm)
- `slits_per_turn` *int* : number of mirrors on the circumference of the disk
- `relative_distance_correction_prameters` *float*  : range of RDS value cracterising disk defaults
- `camelback_threshold` *float*  : cutting threshold on the normalized signal to avoid camel back shapes
- `REMP_reference_threshold` *float*  : REMP threshold to detect references on a normalised signal

#### Other
- `tdms_minimum_size` *int* : under this siwe file are considered as corrupted and are not processed
- `ffset_center` *float* : center of the disk on the LabView application
- `speed` *float*  : scanning speed in rad/s

#### Time ranges
- `133rs_IN_rang` *[float, float]'*:  time range for IN-scan at 133 rad/s in s
- `133rs_OUT_rang`  *[float, float]* :  time range for OUT-scan at 133 rad/s in s
- `55rs_IN_range` *[float, float]'* :  time range for IN-scan at 55 rad/s in s
- `55rs_OUT_range` *[float, float]'*:  time range for OUT-scan at 55 rad/s in s

#### Analysis window 
- `positions_for_fit` *[%, %]* : range of laser position to be used for the calibration curve fitting 
- `positions_for_analysis` *[%, %]* : range of laser position to be used for resiudals computation

#### Filters 
- `OPS_processing_filter_freq` *float*  : cutting frequency of the low pass filter applied to the OPS signal
- `peaks_detection_filter_freq` *float*  : cutting frequency of the low pass filter applied to the photodiode signal



Default file:


```Python
#-----------------------------------------------------
[Simulation]
#------------------- Values in meters and seconds ----

wire_position_error_sigma = 15e-6
scan_speed = 133 * 150e-3
cycle_period = 20e-6


#-----------------------------------------------------
[Beam characteristics]
#------------------------------- Values in meters ----

gauss_beam_sigma = 200e-4
gauss_beam_position = 0

#-----------------------------------------------------
[LabView output]
#-----------------------------------------------------

# Naming #
data_SA = 'DISC PHOTODIODE HOME'
data_SB = 'DISC PHOTODIODE IN'
data_PD = 'WIRE PHOTODIODE'
automatic_ranging = 'Data Description start-stop windows 1 and 2'

## Comments-----------------------
# Old configuration #
#data_SA = 'DISC PHOTODIODE HOME'
#data_SB = 'DISC PHOTODIODE IN'
#data_PD = 'WIRE PHOTODIODE'

# Current configuration #
#data_SA = ['DISC PH. HOME dir IN', 'DISC PH. HOME dir HOME']
#data_SB = ['DISC PH. IN dir IN', 'DISC PH. IN dir HOME']
#data_PD = ['WIRE PH. dir IN', 'WIRE PH. dir HOME']
#---------------------------------


#-----------------------------------------------------
[OPS processing parameters]
#-------------------------------- Time in seconds ----
# OPS #
sampling_frequency = 20e6
prominence = 0.08
slits_per_turn = 29374
relative_distance_correction_prameters = [1.8, 2.1]
camelback_threshold = 0.7
REMP_reference_threshold = 0.5

# Other #
tdms_minimum_size = 20000000
offset_center = 11
speed = 55

# Time ranges #
133rs_IN_range = [0, 0.05]
133rs_OUT_range = [0.380, 0.420]

55rs_IN_range = [0, 0.0800]
55rs_OUT_range = [0.340, 0.400]

# Analysis window #
positions_for_fit = [0, 100]
positions_for_analysis = [0, 100]

# Filters #
OPS_processing_filter_freq = 1e6
peaks_detection_filter_freq = 50e3

#Fatigue test#
fatigue_test = no

#-----------------------------------------------------
[Scanner parameters]
#----------------------------------- Lengths in m ----

fork_length = 0.150
disk_center = 0.085

```














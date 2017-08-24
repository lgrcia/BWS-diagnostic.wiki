## Multiple calibration analysis using BWS-diagnostic library

Multiple calibration anlalysis is done with the functions:

* [`plot_multiple_calibrations_analysis`](**`plot_calibration`**)
* [`plot_global_residuals`](**`plot_all_positions`**)
* [`plot_residuals_shape`](`plot_all_speed`)




#### **`plot_multiple_calibrations_analysis`** :

Plot all the residuals (with respect to the calibration curve when doing the processing in [Multiple calibration analysis](Multiple cqlibrqtion analysis) ) and their histogram

* **attributes**:
  * `folder_name` _string_ : name of the **PROCESSED folder**
  * `in_or_out` _string_ : _'IN'_ or _'OUT'_ to study IN-scans or OUT-scans
  * `save` _(optional) boolean_ : save or not the figure(s)
  * `saving_name`  _(optional) string_ : path where the figure(s) are going to be saved

Example:

```python
from lib import diagnostic_tools as dt

PROCESSED_folders = ["D:PROCESSED_folder_1",
                     "D:PROCESSED_folder_2",
                     "D:PROCESSED_folder_3",
                     "D:PROCESSED_folder_4",
                     ...]

# Plot the analysis of multiple calibrations
dt.plot_multiple_calibrations_analysis(folders=PROCESSED_folders, in_or_out='IN')
```
![psb_laboratory_prototype_multiple_calibrations_analysis_in](images/psb_laboratory_prototype_multiple_calibrations_analysis_in.png)



#### **`plot_global_residuals`** :

Plot all the residuals (with respect to the calibration curve when doing the processing in [Multiple calibration analysis](Multiple cqlibrqtion analysis) ) as if considered comming from the same calibration. Plot an histogram of the complete data

- **attributes**:
  - `folder_name` _string_ : name of the **PROCESSED folder**
  - `save` _(optional) boolean_ : save or not the figure(s)
  - `saving_name`  _(optional) string_ : path where the figure(s) are going to be saved

Example:

```python
from lib import diagnostic_tools as dt

PROCESSED_folders = ["D:PROCESSED_folder_1",
                     "D:PROCESSED_folder_2",
                     "D:PROCESSED_folder_3",
                     "D:PROCESSED_folder_4",
                     ...]

# Plot all the residuals in one plot as if they were part of the same calibration
dt.plot_global_residuals(folders=PROCESSED_folders)

```

![fatigue_test_overall_residuals](images/fatigue_test_overall_residuals.png)

#### **`plot_residuals_shape`** :

Plot the residuals shape of different calibration (residuals are computed with respect to the calibration curve when doing the processing in [Multiple calibration analysis](Multiple cqlibrqtion analysis) )

**attributes**:

- - `folder_name` _string_ : name of the **PROCESSED folder**
  - `save` _(optional) boolean_ : save or not the figure(s)
  - `saving_name`  _(optional) string_ : path where the figure(s) are going to be saved

Example:

```python
from lib import diagnostic_tools as dt

PROCESSED_folders = ["D:PROCESSED_folder_1",
                     "D:PROCESSED_folder_2",
                     "D:PROCESSED_folder_3",
                     "D:PROCESSED_folder_4",
                     ...]

# Plot all the residuals in one plot as if they were part of the same calibration
dt.plot_global_residuals(folders=PROCESSED_folders)
```

![fatigue_calibrations_residuals_shape](images/fatigue_calibrations_residuals_shape.png)

## Cross-Calibration processing

Before analysing different calibration together, a post-processing is necessary.

For a given `PROCESSED_folder`, the file `PROCESSED_folder/calibration_results.mat` contains post-processed information of the calibration. 

Here is its content:

| Name                          |  Size   |   Type   | Description                              |
| :---------------------------- | :-----: | :------: | :--------------------------------------- |
| **center_IN**                 |  **1**  | *double* | offset between the data and the theoretical curve (mm) for IN-scans ($mm$) |
| **center_OUT**                |  **1**  | *double* | offset between the data and the theoretical curve (mm) for OUT-scans ($mm$) |
| **f**                         |    -    | *string* | Theoretical equation : $b-c\cos{(\pi-x+a)}$ |
| **f_parameters_IN**           |  **3**  | *double* | $ [a, b, c]$ parameters of the fitted curve for IN-scans (usually given in ($mm$)) |
| **f_parameters_OUT**          |  **3**  | *double* | $ [a, b, c]$ parameters of the fitted curve for OUT-scans (usually given in ($mm$)) |
| **laser_position_IN**         |  **n**  | *double* | Laser position for each IN-scans ($mm$)  |
| **laser_position_OUT**        |  **n**  | *double* | Laser position for each OUT-scans ($mm$) |
| **laser_position_IN_mean**    | **n/s** | *double* | Unique laser poisition for IN-scans ($mm$) |
| **laser_position_OUT_mean**   | **n/s** | *double* | Unique laser poisition for OUT-scans ($mm$) |
| **origin_file**               |  **-**  | *string* | Path of a PROCESSED folder with a different calibration curve called **origin-curve** ($mm$) |
| **residuals_IN**              |  **n**  | *double* | Residuals of the calibration IN-scans using the calibration's fitted curve ($mm$) |
| **residuals_IN_origin**       |  **n**  | *double* | Residuals of the calibration IN-scans using the **orign-curve** ($mm$) |
| **residuals_IN_origin_mean**  | **n/s** | *double* | Residuals of the calibration IN-scans using the **orign-curve** averaged at each different **laser_position_IN_mean** ($mm$) |
| **residuals_OUT**             |  **n**  | *double* | Residuals of the calibration OUT-scans using the **orign-curve** ($mm$) |
| **residuals_OUT_origin**      |  **n**  | *double* | Residuals of the calibration OUT-scans using the **orign-curve ($mm$)** |
| **residuals_OUT_origin_mean** | **n/s** | *double* | Residuals of the calibration OUT-scans using the **orign-curve** averaged at each different **laser_position_OUT_mean** ($mm$) |
| **sigma_IN**                  |  **1**  |  double  | spreading of the IN-scans residuals ($\mu m$) |
| **sigma_OUT**                 |  **1**  |  double  | spreading of the OUT-scans residuals ($\mu m$) |

with ***n*** the total number of scans and **s** the number of scan per laser positions



Then, when post-processing the PROCESSED folder you have the choice:

* Compute the residuals **using the calibration's fitted curve**

* Compute the residuals **using the origin-calibration's fitted curve**

* Compute the residuals **using the mean calibration curve of a set of calibrations**

  ​



#### Post-processing with the BWS-diagnostic library

To post-process a calibration PROCESSED folder and generate a new ***calibration_results.mat*** file, here is the class to use :

***class*** `ProcessCalibrationResults` :

* **attributes** (for the object instantiation):
  * `folders` *list* : list of PROCESSED folder to post-process
  * `reference_folder` *(optional) string* : PROCESSED folder - the algorithm will then use the calibration curve of this folder to compute the residuals of the `folders` calibrations
  * reference_file *(optional) string* : file containing `f_parameters_IN` and ` f_parameters_OUT` - the algorithm will then use the calibration curve based on these parameters to compute the residuals of the `folders` calibrations
  * `mean_fit` *boolean* : use the mean calibration curve of the `folders` calibrations to plot the residuals


Example:


```Python
folders = ["D:/PROCESSED_folder_1",
           "D:/PROCESSED_folder_2",
           "D:/PROCESSED_folder_3",
           ...]

# To compute origin_residuals as the residuals w.r.t. their proper calibration curve
ps = ops.ProcessCalibrationResults(folders)
ps.run()

# To compute origin_residuals as the residuals w.r.t. a PROCESSED folder calibration curve
ps = ops.ProcessCalibrationResults(folders, reference_folder = 'D:/reference_folder')
ps.run()

# To compute origin_residuals as the residuals w.r.t. a file calibration curve
ps = ops.ProcessCalibrationResults(folders, reference_file = 'D:/reference_file')
ps.run()

# To compute origin_residuals as the residuals w.r.t. the mean of all the calibrations curves
ps = ops.ProcessCalibrationResults(folders, mean_fit = True)
ps.run()
```

####  

#### Post-processing with the BWS-diagnostic GUI

You can post-process and analyse several calibration folders with the **BWS-diagnostic expert application**.

1. Go on the upper tab `Multiple calibration analysis`

2. Choose the folder containing the PROCESSED folder in `Search in Folder`

3. `Import` and then select on the list the folder you want to choose

   * To add a folder to the post-processing seletc it in the upper list and press `+`
   * To remove a folder from the post-processing select it in the lower list and press `-`
   * To clean the post-processing folder list press `reset`
   * To put all the upper list folder into the post-processing list press `all`

4. Choose you post-processing options

   * `Use a specific reference folder` : 

     To compute origin_residuals as the residuals w.r.t. a PROCESSED folder calibration curve

   * `Use mean curve as reference` : 

     To compute origin_residuals as the residuals w.r.t. the mean of all the calibrations curves

   * `Each calibration use their proper` : 

     To compute origin_residuals as the residuals w.r.t. their proper calibration curve

5. `Process` to post-process the folder from your post-processing folder list

6. `Plot multiple analysis` to plot the results



Note that if you already post-processed the folder you can directly press `Plot multiple analysis` to see the results. 



And you are done :collision: 


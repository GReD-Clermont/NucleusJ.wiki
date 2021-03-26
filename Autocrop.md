# Table of content 
[[_TOC_]]

## Description 
To extract large numbers of nuclei from a wide-field image, we have designed a process called autocrop here performed in 3D although this can also be achieved for 2D images. The basic principles of the autocrop process relies on a simple Otsu threshold method applied to the wide-field image. A bounding box surrounding the 3D nuclei are defined to crop the nuclei from the wide-field image. To avoid to select too many objects which are not nuclei, a simple and scalable size filter was introduced. A second scalable filter allow to limit the number of multiple boxes for a given nucleus especially for large nuclei. Autocrop parameters are set by default but can be modified prior to the analysis through a configuration file (config file).

## Running autocrop (default parameters)

First click on Autocrop NucleusJ 2 in NucleusJ2.0 plugin menu :

<div align="center">

![NUCLEUSJ2-PLUGIN-MENU_CUT](uploads/e1362ab2773fd2e13cae0aaaf6f1a5fa/NUCLEUSJ2-PLUGIN-MENU_CUT.png)

</div>

Then choose a folder containing one or several images to crop as input and an output folder in the following window :

<div align="center">

![Autocrop_window](uploads/c48791bb9a20a91da7ebb00b3c583b51/Autocrop_window.png)

</div>

## Autocrop results 

After cropping you will obtain in tree folders and one results file :

<div align="center">
![results_folder](uploads/f69d015113141929e74858f872927df1/results_folder.png)
</div>

* coordinates folder contain one text file per image analyzed. It contains a 3D crop position relative to input image and a summary of the analysis : 

<div align="center">
![Coordinates_file_exemple_PPT](uploads/26ead7b220c2d54e0a3ea63de99a59bc/Coordinates_file_exemple_PPT.png)
</div>

* nuclei folder contain one file per crop obtain with the structure name InputImageName_CropNumber_ChannelNumber. Exemple : RawImage_0_C0.tif

* zprojection folder contain 1 voxel max projection per input image with the structure named InputImageName_projection. We draw on this projection crop boxes and corresponding numbers, example : 

<div align="center">
![zprojection_exemple_PPT](uploads/0885509e6053b661a4728a2e8cf0e589/zprojection_exemple_PPT.png)
</div>

* result_Autocrop_Analyse.csv contains a summarize of analyzed images (number of crop per image , used Otsu threshold ...) exemple : 

 <div align="center">
![result_autocrop_analyse_PPT](uploads/e330482c549ec5cf568fb35b451926d8/result_autocrop_analyse_PPT.png)
</div>

## List of available parameters

By default there is a list of parameters defined (see next table). You can modify these parameters in graphical interface : 

<div align="center">

![Autocrop_parameters_interface_PPT](uploads/f8ee460ba36838aa284b12c7e6a2f949/Autocrop_parameters_interface_PPT.png)

</div>

Parameters can be modified in the new window : 

<div align="center">

![AUTOCROP-PARAMETERS-WINDOW](uploads/6861d6c3cf0c073cde3eaa6b72f88033/AUTOCROP-PARAMETERS-WINDOW.png)

</div>

Description of the editable parameters : 


| Parameter name   | Default value | Value type | Corresponding number in user interface | Description 
| ---              | ---           | ---        | ---         | ---
| xCropBoxSize | 40  | Int      | 1       | Number of voxels added to xmin and xmax of the connected component defining the final box size in x
|yCropBoxSize |40|Int|2|Number of voxels added to ymin and ymax of the connected component defining the final box size in y
|zCropBoxSize|20|Int|3|Number of voxels added to zmin and zmax of the connected component defining the final box size in z
|minVolumeNucleus|1|Int|4|Minimum volume of detected object|
|maxVolumeNucleus|2147483647|Int|5|Maximum volume of detected object
|thresholdOSTUcomputing|20|Int|6|Minimal default OTSU threshold
|channelToComputeThreshold|0|Int|7|Channel number used to compute OTSU threshold (Channel 1 is 0 etc)
|slicesOTSUcomputing|0|Int|8|Slice start used to compute OTSU threshold
|boxesPercentSurfaceToFilter|50|Int|9|Surface percent of boxes to groups them
|boxesRegroupement|true|boolean|true/false|Activation of boxes regroupement
|xcal| 1| Double| 11 | X calibration value
|ycal| 1| Double| 12 | Y calibration value
|zcal| 1| Double| 13 | Z calibration value



If a special parameter configuration is needed/necessary, a config file can be used. A config file can be selected before analyzing : 

<div align="center">
![Autocrop_config_file_selection_window_PTT](uploads/7d1e1f2b533940b4f28994e548a515dd/Autocrop_config_file_selection_window_PTT.png)
</div>


The config file is text file containing one parameter per line composed of ParameterName:ParameterValue. “In this example, the x and y sizes of the cropping boxes and the minimal OTSU threshold are modified: 

<div align="center">
![config_file_exemple](uploads/f7ce033026b4470df64bc02393e28f1f/config_file_exemple.png)
</div>


[Back home](https://gitlab.com/DesTristus/NucleusJ2.0/-/wikis/Home)
**Table of content**

[[_TOC_]]

# Abstract 

NucleusJ 2.0 is a new release of NucleusJ, in which image processing is achieved more quickly using a command-line user interface. Starting with large collection of 3D nuclei, segmentation can be performed by the previously developed Otsu-modified method or by a new 3D gift-wrapping method, taking better account of nuclear indentations and unmarked nucleoli.

A discrete geometric method was introduced to improve the surface area calculation, a key parameter when studying nuclear morphology, replacing an imageJ default tool by a new one that includes pixel context information.

To increase the number of nuclei considered in a single analysis, a method was introduced to delimit an automatic bounding volume (autocrop) around each nucleus of a 3D wide-field stack containing ten to a hundred nuclei. Each of the collected nuclei can then be segmented through two complementary methods, either based on the Otsu threshold method or on edge-detection through a 3D gift-wrapping method.

# How to install NucleusJ2.0 

You can download NucleusJ2.0 [jar](https://gitlab.com/api/v4/projects/19044962/packages/maven/burp/NucleusJ_2/1.1.0/NucleusJ_2-1.1.0.jar) . There is 2 ways to use it : 

* Use NucleusJ2 with an graphical interface through [fiji](https://fiji.sc)/[imageJ](https://imagej.nih.gov/ij/download.html) : download the jar file and install it in fiji/imageJ plugin folder (more details [here](https://imagejdocu.tudor.lu/howto/plugins/how_to_install_a_plugin)).

* Use Command Line Interface (CLI) : all NucleusJ2.0 process are available in command line mode. More details for use it and available parameters [here](https://gitlab.com/DesTristus/NucleusJ2.0/-/wikis/Command-Line-Interface).

# Before starting

Most of of functionalities of NucleusJ2 are informatics resource consuming (depending on your image input of course) . We recommend to have at least **8Go of RAM**. 
If you want to use NucleusJ2 as fiji/imageJ plugin , you most increase default memory value (more information [here](https://imagej.nih.gov/ij/docs/install/linux.html))


# List of main fonctions available 

* Autoctop : process rely on a simple Otsu threshold method to isolate object from wide-field image, filter can work 
 with specific threshold or connected component. More details method and utilisation [here]( https://gitlab.com/DesTristus/NucleusJ2.0/-/wikis/Autocrop).

* Nucleus segmentation : method to segment nucleus isolate in a single image. We use a OTSU threshold and a Gift-wrapping method to segment nucleus, more details [here](https://gitlab.com/DesTristus/NucleusJ2.0/-/wikis/Nucleus-segmentation)

* Chromocenter segmentation 

# List of additional fonctions  

* Compute parameters after segmentation

* Generate projection after nuclei filtering 

* Crop from coordinates


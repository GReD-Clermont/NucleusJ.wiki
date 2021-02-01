NucleusJ2.0 is developed to work in command line. Methods are detailed [autocrop](https://gitlab.com/DesTristus/NucleusJ2.0/-/wikis/Autocrop) and [nucleus segmentation](https://gitlab.com/DesTristus/NucleusJ2.0/-/wikis/Nucleus-segmentation). 
To list available options run **java -jar NucleusJ_2-x.x.x.jar -h** or **java -jar NucleusJ_2-x.x.x.jar -help** : 

```
usage: NucleusJ2.0 CLI :
 -a,--action <arg>     Action available:
                       autocrop : crop wide field images
                       segmentation : nucleus segmentation
                       computeParameters : compute paramaters
                       computeParametersDL : compute parameters for
                       machine leaning
                       generateProjection : generate projection from
                       coodinates
                       CropFromCoordinate : crop wide-field image from
                       coordinate
                       GenerateOverlay : generate overlay from images
 -c,--config <arg>     Path to config file
                       To generate config file example in current folder:
                       java -jar NucleusJ_2-1.1.0.jar -h configFileExample
 -in,--input <arg>     Path to input folder containing images to analyse
                       
 -ome,--omero          Use of NucleuJ2.0 in OMERO
                       
 -out,--output <arg>   Path to output results
                       

Command line example : 
java -jar NucleusJ_2-1.1.0.jar  -action segmentation -input path/to/input/folder/ -output path/to/output/folder/ 

usage: NucleusJ2.0 OMERO MODE:
 -a,--action <arg>      Action available:
                        autocrop : crop wide field images
                        segmentation : nucleus segmentation
 -c,--config <arg>      Path to config file
                        To generate config file example in current folder:
                        java -jar NucleusJ_2-1.1.0.jar -h
                        configFileExample
 -g,--group <arg>       Group in OMERO
 -ho,--hostname <arg>   Hostname of the OMERO serveur
 -in,--input <arg>      OMERO  inputs 2 information separated with slash
                        separator :  Type input: dataset, project, image,
                        tag Input id number
                        Exemple :
                        dataset/1622
 -ome,--omero           Use of NucleuJ2.0 in OMERO
                        
 -out,--output <arg>    Path to output folder containing images to analyse
                        
 -p,--password <arg>    Password in OMERO
 -pt,--port <arg>       Port used by OMERO
 -u,--username <arg>    Username in OMERO

Command line example : 

java -jar NucleusJ_2-1.1.0.jar  -omero -action segmentation -input path/to/input/folder/ -output path/to/output/folder/ -hostname omero-server-adress -port 0 -group 000

```

[Back home](https://gitlab.com/DesTristus/NucleusJ2.0/-/wikis/Home)



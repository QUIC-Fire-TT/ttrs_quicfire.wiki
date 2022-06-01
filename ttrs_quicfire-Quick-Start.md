After installation, you might be eager to get started with the library. 
This guide will give you a quick overview of how to get started. This guide assumes
you have followed the [installation](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/Installation) 
instructions and are in the fastfuels conda enviornment.

### Table of Contents
* [Using the Example Project](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/ttrs_quicfire-Quick-Start#Using-the-Example-Project)
* [Creating a New Project](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/ttrs_quicfire-Quick-Start#Creating-a-New-Project)
* [Writing Your First Script](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/ttrs_quicfire-Quick-Start#Writing-Your-First-Script)
    * [Prerequisites](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/ttrs_quicfire-Quick-Start#Prerequisities)
    * [The Basics](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/ttrs_quicfire-Quick-Start#The-Basics)
    * [Initial Setup](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/ttrs_quicfire-Quick-Start#Initial-Setup)
    * [Building the Burn Plot Domain](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/ttrs_quicfire-Quick-Start#Building-the-Burn-Plot-Domain)
    * [Building the Fast Fuels Domain](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/ttrs_quicfire-Quick-Start#Building-the-Fast-Fuels-Domain)
    * [Creating Fuel Breaks](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/ttrs_quicfire-Quick-Start#Creating-Fuel-Breaks)
    * [Modifying Moisture](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/ttrs_quicfire-Quick-Start#Modifying-Moisture)
    * [Building a Windfield](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/ttrs_quicfire-Quick-Start#Building-a-Windfield)
    * [Building Ignitions](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/ttrs_quicfire-Quick-Start#Building-Ignitions)
    * [Final Step](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/ttrs_quicfire-Quick-Start#Final-Step)
    * [Example](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/ttrs_quicfire-Quick-Start#Example)

## Using the Example Project
Start by downloading the example setup 
[here](https://github.com/QUIC-Fire-TT/ttrs_quicfire/tree/main/EXAMPLE_SETUP).
Once you have it downloaded, you should be able to run it without issue and it should
generate quicfire input files in the ```Run``` folder. If it does not, start by checking
your [installation](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/Installation).

This project is the basis for the rest of this guide, so follow as we work through it.

## Creating a New Project
This section of the quickstart guide will walk you through setting up a new project using ttrs_quicfire.

1. Create your project directory and change directories into it.
```console
(fastfuels) system:your_dir user$ mkdir [dir_name]
(fastfuels) system:your_dir user$ cd [dir_name]
```

2. Next, create a new directory called ```Shapefiles```. This directory will hold the shapefiles for the burn plot.
```console
(fastfuels) system:your_dir user$ mkdir Shapefiles
```

3. Next, populate your ```Shapefiles``` directory with your shape files. By default these files are named the following:
    * ```burn_plot.shp```
    * ```roads.shp```
    * ```streams.shp```
    * ```wetlands.shp```
    > **NOTE:** Only ```burn_plot.shp``` is required. The model is modified based on which ones are provided and how functions
    are called. This allows for the easy customization of the model inputs.

4. Next, create your main python script called ```main.py``` or something similar. This will be explained in the next
[section](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/ttrs_quicfire-Quick-Start#Writing-Your-First-Script).

Your current directory structure should look as follows.

```console
(fastfuels) system:your_dir user$ find .
./Shapefiles
./Shapefiles/burn_plot.shp
./Shapefiles/roads.shp
./Shapefiles/streams.shp
./Shapefiles/wetlands.shp
./main.py
```

## Writing Your First Script

### Prerequisites
This quickstart guide assumes you know the basics of python. 
The python tutorials can be found [here](https://docs.python.org/3/tutorial/).

This guide will give a quick overview of how to get started and build inputs for a quicfire model run. 
There will be examples given but likely the scope of your inputs will exceed these examples. 
Please reference the [quicfire API](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/API-Reference) for all of the library functions.

### The Basics
The main two structures ttrs_quicfire relies on are the [Domain_Params](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/quicfire) 
Class and [QF_Fuel_Arrays](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/quicfire).
The Domain class is built from the initial shape file input and is used for the building 
of other shape files like the ignition pattern. The QF_Fuel_Arrays are built off the shape 
files and allow the modification of the fuels based on things like roads, streams, and 
different terrain types such as wetlands.

### Initial Setup
To get started, start by importing ttrs_quicfire, os, and sys and setting up your shapefile path. The default shapefile path is ```Shapefile``` in the same directory as your script. This is outlined in the [Creating a New Project](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/ttrs_quicfire-Quick-Start#creating-a-new-project-) section. This can be done with the following code:

```python
import os, sys
import ttrs_quicfire as qf

shape_paths = qf.Shapefile_Paths()
```

### Building the Burn Plot Domain
The ```Domain``` class is used to store all important information about the sizing of the burn plot, as well as important path information for shapefiles and outputs. To generate the domain from a ```burn_plot.shp``` file, use the following, where buffer is the number of cells outside the burn plot and QF_Path is the name of your output directory.

```python
dom = qf.dom_from_burn_plot(shape_paths, buffer=30, QF_PATH=os.path.join(os.getcwd(), 'Run'))
```

### Building the Fast Fuels Domain
The ```QF_Fuel_Arrays``` class is used to store all important fuel imformation about the burn plot. This is required to be built before any modification of fuels to the plot. To do this, use the following command. Once you run the script once and get the fastfuels files, the FF_request can be set to False for a faster build time.

```python
qf_arrs = qf.build_ff_domain(dom, FF_request=True)
```

### Creating Fuel Breaks
The ```build_fuelbreak()``` function allows for the creation of fuel breaks from shapefiles. It takes a shapefile and buffer parameter. The default shapefile is the burn plot, allowing for the easy creation of a perimeter fuel break. The buffer parameter is the width of the break on either side of the shape in meters and defaults to ```3m```. A few examples are given below:

```python
qf_arrs.build_fuelbreak(buffer=10) # Builds a 10m perimeter fuel break
qf_arrs.build_fuelbreak(shape_path=shape_paths.stream, buffer=1) # Builds a 1m fuel break near the streams
qf_arrs.build_fuelbreak(shape_path=shape_paths.roads) # Builds a 3m fuel break around the roads
```

### Modifying Moisture
Moisture is provided on a scale from 0 to 1. You can either manually modify the moisture for the entire plot or modify it based on terrain like a wetland. 

For updating surface moisture, two parameters can be provided: moisture in the plot and moisture outside the plot. The moisture in the plot defaults to ```0.1``` and the moisture outside the plot defaults to whatever the moisture in the plot is. Examples are given below.

```python
qf_arrs.update_surface_moisture() # Moisture in and outside the plot are set to 0.1
qf_arrs.update_surface_moisture(moist_in_plot=0.03) # Moisture in and outside the plot are set to 0.03
qf_arrs.update_surface_moisture(moist_in_plot=0.07, moist_out_plot=1) # Moisture in the plot is set to 0.07 and moisture outside the plot is set to 1
```

For modifying based on wetlands, ensure you have a ```wetlands.shp``` file. Two parameters are provided: the moisture and bulk density. If nothing is provided, no changes are made. Otherwise, the area of the wetlands shape file is updated to be the new moisture and bulk density.

```python
qf_arrs.mod_wetlands(fmc=0.5, bulk_density=3) # Changes wetland moisture to 0.5 and bulk density to 3
```

### Building a Windfield
To build a windfield, you need two variables: average wind speed and direction. 
Wind speed is in ```m/s``` and wind direction is expressed as where the wind is 
coming from on a ```0-359``` degree compass. This means a wind direction
of ```225``` is blowing northeasterly. This can be done with the following function:

```python
qf_arrs.calc_normal_windfield(start_speed=1.5, start_dir=225)
```

### Building Ignitions
To build ignitions, use one of the ignition functions. These functions will build
ignitions based on a varying number of parameters. For this example, we will use atv ignitions.
The atv ignition function takes in a varying number of parameters. For this example, we
will use wind direction and line spacing in chains. Providing the wind direction allows
for the automation of ignitions being built downwind and in the proper direction across
the unit. The line spacing crates ignitions that are spaced properly in the unit.

```python
qf.atv_ignition(dom, wind_dir=225, line_space_chain=2)
```

### Final Step
Finally, you will need to add the following function to finish building the run.

```python
qf.build_qf_run(qf_arrs)
```

### Example
Below is an example script for an entire run as provided in the 
[EXAMPLE_SETUP](https://github.com/QUIC-Fire-TT/ttrs_quicfire/tree/main/EXAMPLE_SETUP):
```python
import os, sys
import ttrs_quicfire as qf

###Building and Tracking Shapefiles
#Track path to shapefiles that exist:
shape_paths = qf.Shapefile_Paths()

#Build domain class from shape
dom = qf.dom_from_burn_plot(shape_paths, buffer=30, QF_PATH= os.path.join(os.getcwd(), 'Run2'))

#Build FF Fuel domain
qf_arrs = qf.build_ff_domain(dom, FF_request=True)
#Fuel breaks
qf_arrs.build_fuelbreak() #default build 3m fuel break around the plot
qf_arrs.build_fuelbreak(shape_paths.streams, buffer = 1)
qf_arrs.build_fuelbreak(shape_paths.roads, buffer = 5)
#Update FMC
qf_arrs.update_surface_moisture(moist_in_plot=0.07, moist_out_plot=1)
#Modify Wetlands
qf_arrs.mod_wetlands(fmc=0.5, bulk_density=3)

#Build ignition file and windfield
avg_wind_speed = 1.5
avg_wind_dir = 225

qf.atv_ignition(dom, wind_dir=avg_wind_dir, line_space_chain = 2)
qf_arrs.calc_normal_windfield(start_speed = avg_wind_speed, start_dir = avg_wind_dir)

qf.build_qf_run(qf_arrs)
```
After installation, you might be eager to get started with the library. 
This guide will give you a quick overview of how to get started. This guide assumes
you have followed the [installation](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/Installation) 
instructions and are in the fastfuels conda enviornment.

## Creating a New Project <FIXME probably needs correcting for other files needed>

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
different terrain types such as wetlands. The example below shows a short script that builds 
a quicfire run: <TODO make this much more in depth with other examples and then the final example>

### Example
```python
import ttrs_quicfire as qf

###Building and Tracking Shapefiles
#Track path to shapefiles that exist:
shape_paths = qf.Shapefile_Paths()

#Build domain class from shape
dom = qf.dom_from_burn_plot(shape_paths, buffer=30, QF_PATH= os.path.join(OG_PATH, 'Run2'))

#Build FF Fuel domain
qf_arrs = qf.build_ff_domain(dom, FF_request=True)
#Fuel breaks
qf_arrs.build_fuelbreak() #default build 6m fuel break around the plot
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
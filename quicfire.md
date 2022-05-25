The ```quicfire``` module the base module for the ```ttrs_quicfire``` library. This module is the primary way
to modify and build input files for your simulation.

## Table of Contents
* Classes
    * [Shapefile_Paths](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/quicfire#Shapefile_Paths)
    * [Domain_Params](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/quicfire#Domain_Params)
    * [QF_Fuel_Arrays](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/quicfire#QF_Fuel_Arrays)
    * [WindShifts](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/quicfire#WindShifts)
* [Util Functions](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/quicfire#Util-Functions)

<hr>

# Shapefile_Paths

The ```Shapefile_Paths``` class contains the system paths for each of the possible shapefile inputs.

## Parameter Summary
| name | details |
|------|---------|
| SHAPE_PATH | The root path to the shape files. By default is set to ```Shapefile``` in the current working directory. |
| burn_plot | The path to the burn plot shape file. By default is set to ```burn_plot.shp```. |
| roads | The path to the roads shape file. By default is set to ```roads.shp```.  |
| streams | The path to the streams shape file. By default is set to ```streams.shp```.  |
| wetlands | The path to the wetlands shape file. By default is set to ```wetlands.shp```.  |
| ignitions | The path to the ignitions shape file. By default is set to ```ignitions.shp```.  |


## Function Details

### init
```def __init__(self, SHAPE_PATH='default', burn_plot='burn_plot.shp', roads='roads.shp', streams='streams.shp', wetlands='wetlands.shp', ignitions='ignitions.shp')```

The ```Shapefile_Paths``` initialization function.

<hr>

# Domain_Params

The ```Domain_Params``` class contains important numbers about the burn plot. This includes certain dimensional
data and times.

## Parameter Summary
| name | details |
|------|---------|
| X_length | Width of the domain [m]. |
| Y_length | Height of the domain [m]. |
| dx | The x dimensions [m]. |
| dy | The y dimensions [m]. |
| dz | The z dimensions [m]. | 
| nx | Number of x cells. Calculated by X_length / dx. |
| ny | Number of y cells. Calculated by Y_length / dy. |
| nz | Number of z cells. |
| qu_nz | ... <TODO> |
| qu_height | ... <TODO> |
| x_min | The shape file x min [m]. |
| y_min | The shape file y min [m]. |
| x_center | ... <TODO> |
| y_center | ... <TODO> |
| sim_time | The simulation time. <Maybe FIXME> | 
| shape_paths | The path to the shape files. The default is ```None```.|
| QF_Path | The path to the run outputs. The default is ```Run```. |
| ToCopy | The path to the files needing to be copied. The default is ```FilesToCopy```. |

## Function Details

### init
```def __init__(self, X_length=400, Y_length=400, dx=2, dy=2, dz=1, nz=128, xmin=None, ymin=None, x_center=None, y_center=None, shape_paths=None, QF_PATH='default', ToCopy_PATH='default')```

The ```Domain_Params``` initialization function.

<hr>

# QF_Fuel_Arrays

The ```QF_Fuel_Arrays``` class contains the fuel data for the burn plot.

## Parameter Summary
| name | details |
|------|---------|
| dom | The domain for the run. |
| rhof | The bulk density data imported from ```bulk_density.dat```. |
| rhof_name | The file name for the density data. The default is ```bulk_density.dat```. |
| moist | The moisture data imported from ```moisture.dat```. |
| moist_name | The file name for the moisture data. The default is ```moisture.dat```. |
| depth | The depth data imported from ```'depth.dat```. |
| depth_name | The name for the depth data. The default is ```'depth.dat```. |
| fuel_arrs | A list of the data containing rhof, moist, and depth. | 
| name_arrs | A list of the file names containing rhof_name, moist_name, and depth_name. |

## Function Details

### init
```def __init__(self, domain, FUEL_PATH)```

The ```QF_Fuel_Arrays``` initialization function.

<hr>

### export_fuel
```export_fuel(self, QF_PATH='default')```

Exports the fuel data to a ```.dat``` file in the output directory.

#### **Parameters:**
| name | details |
|------|---------|
| QF_PATH | The path to the output directory. Defaults to the [Domain_Params](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/quicfire#Domain_Params) specified directory. |

#### **Returns:**
None

<hr>

### update_surface_moisture
```update_surface_moisture(self, moist_in_plot=0.1, moist_out_plot='default')```

Updates the moisture for each cell in the plot.

#### **Parameters:**
| name | details |
|------|---------|
| moist_in_plot | The moisture content in the plot. Defaults to ```0.1```. | <FIXME>
| moist_out_plot | The moisture content outside the plot. Defaults to ```moist_in_plot```. | <FIXME>

#### **Returns:**
None

<hr>

### mod_wetlands
```mod_wetlands(self, fmc='default', bulk_density='default')```

Removes modified fuel within wetlands.

#### **Parameters:**
| name | details |
|------|---------|
| fmc | The fmc to apply to the wetlands. Defaults to ```...```. | <FIXME>
| bulk_density | The bulk density to apply to the wetlands. Defaults to ```...```. | <FIXME>

#### **Returns:**
None

<hr>

### mask_from_shape
```mask_from_shape(self, shape)```

Builds a mask from a specified shape for use in modifying fuel on the burn plot.

#### **Parameters:**
| name | details |
|------|---------|
| shape | The shape to build the mask. |

#### **Returns:**
bbox

<hr>

### build_fuelbreak
```build_fuelbreak(self, shape_path='default', buffer = 3)```

Builds a fuelbreak around roads.

#### **Parameters:**
| name | details |
|------|---------|
| shape_path | The file path to the burn plot. Defaults to the [Domain_Params](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/quicfire#Domain_Params) specified directory. |
| buffer | The cell buffer for the fire break on either side of the roads. Defaults to ```3```. |

#### **Returns:**
None

<hr>

### calc_normal_windfield
```calc_normal_windfield(self, start_speed, start_dir, shift_int=300)```

Builds a [WindShifts](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/quicfire#WindShifts) class for wind simulation.

#### **Parameters:**
| name | details |
|------|---------|
| start_speed | The wind start speed [mph]. | <FIXME maybe knots?>
| start_dir | The wind start direction expressed in heading [0-359]. |
| shift_int | The interval between wind shifts [s]. |

#### **Returns:**
None

<hr>


# WindShifts

The ```WindShifts``` class contains information on the wind speed and directions for the quicfire input files.

## Parameter Summary
| name | details |
|------|---------|
| SIM_START_TIME | The simulation start time in ... <FIXME> |
| times | A list of all the simulation time points from the start to the end. |
| SENSOR_HEIGHT | The sensor height [m]. | <FIXME>
| dirs | A list of wind directions. | <FIXME>
| speeds | A list of wind speeds. | <FIXME>

## Function Details

### init
```def __init__(self, sim_time, start_speed, start_dir, SENSOR_HEIGHT=6.1, shift_int=300, build=True)```

The WindShifts initialization function.

<hr>

### build_wind_field
```build_wind_field(self, num_values, dirs, speeds)```

Generates random wind directions and speeds.

#### **Parameters:**
| name | details |
|------|---------|
| num_values | The number of wind speed and directions to generate. |
| dirs | The list of directions to append to. |
| speeds | The list of speeds to append to. |

#### **Returns:**
None

<hr>


# Util Functions

### atv_ignition
```atv_ignition(dom, wind_dir, num_ignitors = 3, line_space_chain = 1, ig_type='strip', dash_int_chain = 0.5, dot_int_chain = 0.25, ignitors_wait_time = 20, ignition_num_wait_time = 0, ADD_TIME_AFTER_LAST_IG = 1800, SPEED_OF_IGNITION = 1)```

Builds ignition shape files for atv ignitions.

#### **Parameters:**
| name | details |
|------|---------|
| dom | The domain for the run. |
| wind_dir | The initial wind direction to decide the ignition pattern. |
| num_ignitors | <TODO> |
| line_space_chain | The separation of ignition lines in chains. Defaults to ```1``` |
| ig_type | The type of ignition pattern. Defaults to ```strip```. |
| dash_int_chain | <TODO> |
| dot_int_chain | <TODO> |
| ignitors_wait_time | <TODO> Defaults to ```20```. |
| ignition_num_wait_time | <TODO> Defaults to ```0```. |
| ADD_TIME_AFTER_LAST_IG | <TODO> Defaults to ```1800```. |
| SPEED_OF_IGNITION | <TODO> Defaults to ```1```. |

#### **Returns:**
None

<hr>

### gen_ig_times
```gen_ig_times(dom, df, ADD_TIME_AFTER_LAST_IG, SPEED_OF_IGNITION)```

Reads in shaplefile of ig location to df and builds ignite.dat

#### **Parameters:**
| name | details |
|------|---------|
| dom | The domain for the run. |
| df | A dataframe containing the ignition locations. |
| ADD_TIME_AFTER_LAST_IG | <TODO> |
| SPEED_OF_IGNITIONS | m/s |

#### **Returns:**
None

<hr>

### print_ignite_dat
```print_ignite_dat(QF_PATH, df)```

Reads in shaplefile of ig location to df and builds ignite.dat.

#### **Parameters:**
| name | details |
|------|---------|
| QF_PATH | Path to ```QF_RUN```. |
| df | Dataframe with ignition locations. |

#### **Returns:**
None

<hr>

### dom_from_burn_plot
```dom_from_burn_plot(shape_paths, buffer=30, QF_PATH='default')```

Builds a [Domain_Params](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/quicfire#Domain_Params) from a burn plot.

#### **Parameters:**
| name | details |
|------|---------|
| shape_paths | The path to ```Shapefiles```. |
| buffer | The buffer size for the bounding box. Defaults to ```30```. |
| QF_PATH | The path to ```QF_RUN```. |

#### **Returns:**
[Domain_Params](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/quicfire#Domain_Params)

<hr>

### build_ff_domain
```build_ff_domain(dom, FUEL_PATH = 'default', FF_request=True)```

Builds a [QF_Fuel_Array](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/quicfire#QF_Fuel_Arrays) using fast fuels and a [Domain_Params](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/quicfire#Domain_Params).

#### **Parameters:**
| name | details |
|------|---------|
| dom | The domain for the run. |
| FUEL_PATH | The path to the fastfuels files. Defaults to ```FF_Fuel```. |
| FF_request | If true, makes a request to fastfuels to get the fuel data. Otherwise, it uses stored data. |

#### **Returns:**
[QF_Fuel_Array](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/quicfire#QF_Fuel_Arrays)

<hr>

### build_qf_run
```build_qf_run(qf_arrs)```

Builds quicfire input files from a [QF_Fuel_Array](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/quicfire#QF_Fuel_Arrays).

#### **Parameters:**
| name | details |
|------|---------|
| qf_arrs | The fuel array to build inputs based on. |

#### **Returns:**
None

<hr>

### default_path
```default_path(folder_name)```

Creates a default path using the pwd + the folder name.

#### **Parameters:**
| name | details |
|------|---------|
| folder_name | The folder name to generate a path to. |

#### **Returns:**
Default path: str, current working directory + folder_name

<hr>

### chain2meter
```chain2meter(val)```

Converts a chain to meters. ```val*20.1168```

#### **Parameters:**
| name | details |
|------|---------|
| val | The numbers of chains. |

#### **Returns:**
meters
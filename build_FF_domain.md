<TODO build_FF_domain description>

The ```build_FF_domain``` module is a utility module to help build a fastfuels domain.

## Table of Contents
* Classes
    * [AlbersEqualAreaConic](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/build_FF_domain#AlbersEqualAreaConic)
* [Util Functions](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/build_FF_domain#Util-Functions)

# AlbersEqualAreaConic

Description

## Parameter Summary
| name | details |
|------|---------|
| ambda_0 (float) | origin of longitude |
| a (float) | semi-major axis of earth (GRS80) |
| e2 (float) | eccentricity squared |
| e (float) | eccentricity |
| n (float) | stored map constant |
| C (float) | stored map constant |
| rho_0 (float) | stored map constant |


## Function Details

### init
```__init__(self, phi_1=29.5, phi_2=45.5, phi_0=23.0, lambda_0=-96.0)```

The ```AlbersEqualAreaConic``` initialization function.

<hr>

### forward
```forward(self, lat, lon)```

Performs forward projection from geodetic coordinates to projected coordinates.

#### **Parameters:**
| name | details |
|------|---------|
| lat (float) | latitude |
| lon (float) | longitude |

#### **Returns:**
(x,y) coordinate projected in Albers Equal Area Conic

<hr>

### inverse
```inverse(self, x, y)```

Performs inverse projection from Albers to geodetic coordinates.

#### **Parameters:**
| name | details |
|------|---------|
| x (float) | x projected in Albers |
| y (float) | y projected in Albers |

#### **Returns:**
lat and lon in geodetic coordinates

<hr>

# Util Functions

### fastfuels_access
```fastfuels_access(domain_params,out_dir)```

Opens a connection to the fastfuels index to make a request.

#### **Parameters:**
| name | details |
|------|---------|
| domain_params | The domain for the run. |
| out_dir | The request output directory. |

#### **Returns:**
None

<hr>

### build_ff_domain
```build_ff_domain(dom, out_dir, FF_request)```

Performs inverse projection from Albers to geodetic coordinates.

#### **Parameters:**
| name | details |
|------|---------|
| dom | The domain for the run. |
| out_dir | The request output directory. |
| FF_request | If true, opens a connection to the fastfuels index and makes a request. |

#### **Returns:**
[QF_Fuel_Arrays](https://github.com/QUIC-Fire-TT/ttrs_quicfire/wiki/quicfire#QF_Fuel_Arrays)

<hr>
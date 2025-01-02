# Overview
There are two types of files used by the SLAM Dataset Format. SLAM Dataset Files (.sdf) and SLAM Output Files (.sof). Dataset files store raw sensor data, sensor intrinsic and extrinsic parameters, ground truth data, etc. These files can be thought of as the input to a SLAM system. Output files store the outputs of the SLAM system, usually temporally registered poses and maps. Both files can be extended using the plugin functionality to implement new sensor types, visualizations, ground truth comparisons, etc. 

# Plugins
SDF utilizes a plugin structure to increase flexibility and robustness to new sensors and SLAM methodologies. A core set of plugins is installed along side the base package, enabling the use of most popular visual-inertial datasets.

## Sensor Plugins
Sensor plugins must implement the following interfaces:
* createSensorInstance() => std::shared_ptr\<Sensor\>

## Analysis Plugins
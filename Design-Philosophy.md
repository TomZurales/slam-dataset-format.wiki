# Overview
SDF utilizes a plugin structure to increase flexibility and robustness to new sensors and SLAM methodologies. A core set of plugins is installed along side the base package, enabling the use of most popular visual-inertial datasets.

## Sensor Plugins
Sensor plugins must implement the following interfaces:
* createSensorInstance() => std::shared_ptr\<Sensor\>

## Analysis Plugins
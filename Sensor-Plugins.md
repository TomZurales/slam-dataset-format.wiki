# Sensor Plugin Interface
Any sensor plugin must export the following functions:
* createSensorInstance(std::string name) -> std::shared_ptr<Sensor>
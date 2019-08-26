## PANS::Core  
This module contains basic information required to work with PANS.  
It contains two variations of the same function.  This function is required to set up PANS before using it.

`PANS::Core::Initialize()`  
This version of the function will set up all systems except for the vision system.  Use this function if you're not using the V5 Vision Sensor.  It takes no arguments and returns a ReturnResult.

`PANS::Core::InitializeAll(int visionPort)`  
This version of the function will set up all systems for use.  Use this function if you are using the V5 Vision Sensor.  It takes a single argument, the V5 Smart Port that the sensor is plugged into.  It returns a ReturnResult.
# PANS::VisionSystem
VisionSystem handles all the V5 Vision Sensor functionality of PANS.  
> Before using this system, PANS must be **fully** initialized.  See 01. Setup and 02. Core for details.  PANS must be initialized with `InitializeAll(int visionPort)`, not `Initialize()`.  

VisionSystem has a collection of functions for different purposes relating to the use of the V5 Vision Sensor.  
> Nearly all VisionSystem functions return a `ReturnResult`, with the exception of `GetAveragedObject()`, which returns a `pros::vision_object`.

## Functions
### StartSigAveraging
`StartSigAveraging(std::vector<int> sigs, int numObjects = 1, int samples =  10)`  
This function will start vision object average computation.  This system is designed to smooth out the data from vision objects, by taking multiple samples and returning an averaged result.  This function will start the averaging, which will run in a separate task.  
The first argument is the only required one and is an `std::vector<int>` for all the signatures you wish to average.  For example, passing an `std::vector<int>` with contents `1, 3, 4` would tell the system to start averaging all data retrieved from the vision sensor for signatures 1, 3, and 4.  
The other two arguments are optional, with pre-tuned values.  
`numObjects` tells the system how many objects it should compute the average for.  The default is to only compute for the largest object.  
`samples` tells the system how many times it should measure vision data and add it to the average.  This value is tuned to allow for increased precision with minimal lag.  
Example:  
`std::vector sigs = {1, 3};`  
`PANS::VisionSystem::StartSigAveraging(sigs);`
_This will start vision object averaging for signatures 1 and 3, using default tuning values._
___
### GetAveragedObject
`pros::vision_object GetAveragedObject(int size, int sig)`
This function will return vision data that has been averaged.  It behaves exactly the same as the pros function to get a vision object by signature.  
The first argument is `size`, which is what size index you want to retrieve.  It is imperative that the size you say here been setup when you started the averaging system.  For example, don't start the system with default tuning values (which defaults to 1) and then ask for the third largest object.  
The second argument is `sig`, which is what signature you want to retrieve the object from.  It is imperative that the sig you say here been setup when you started the averaging system.  For example, don't start the system by passing `1, 2, 4` and then ask for an object from signature `3`.

This function will return a `pros::vision_object` containing the data of the object requested.  The object will be blank if arguments were invalid.  
Example:  
`pros::vision_object object = PANS:VisionSystem::GetAveragedObject(0, 1);`  
_Returns an object with data for the largest object from signature `1`._
___
### StartSigAveraging
`StopSigAveraging()`  
This function will stop all signature averaging computations.  It is reccomended to do this when you don't need averaged data because your program will run faster.  It takes no arguments.  
Example:  
`PANS::VisionSystem::StopSigAveraging();`  
___
### VisualizeSignature/VisualizeAveragedSignature
`VisualizeSignature(int signature)`  
`VisualizeAveragedSignature(int signature)`  
These two functions perform nearly the exact same thing.  They will render the three largest objects that the `signature` sees to the V5 Brain screen.  They will set everything up, then block all further code from running until the `A` key on the master controller is pressed, which will shutdown this system.  Simply pass a signature, and then point the V5 Vision sensor at a target and it will be displayed on the screen.  This is basically a way to debug your code, by looking at exactly what the vision sensor is seeing.  
Example:  
`PANS::VisionSystem::VisualizeSignature(1);`  
`PANS::VisionSystem::VisualizeAveragedSignature(1);`  
___
___
___
## Advanced Functions
### Initialize
`Initialize(int visionPort)`  
This function will initialize the VisionSystem, starting tasks and setting variables and other functions.  It is called automaticaly by the setup processes detailed in 01. Setup and 02. Core.  
You shouldn't use this function except in very specific circumstances where other methods are impossible.
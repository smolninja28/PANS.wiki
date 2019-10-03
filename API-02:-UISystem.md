# PANS::UISystem  
UISystem handles all of the UI functionality of PANS.  

> Before using this system, PANS must be initialized.  See 01. Setup for details.  

UISystem has a collection of functions for different purposes relating to the UI of both the V5 Robot Brain and the V5 Controller.  These functions are divided into two sections, basic functions for more typical tasks and advanced functions for more complex tasks (like internal rendering).  You will very likely only need to use the basic functions.  
> All UISystem functions return a `ReturnResult`

## Basic Functions  

### MessageController  
`MessageController(std::string text, bool master = true)`  
This function will print a properly formatted message to the V5 Controller screen.  It takes a single mandatory argument, `text`.  Pass any string and it will print to the master controller.  If you pass `false` as the second argument, it will print to the partner controller. The second argument is optional, not including it will simply print to the master controller.  
> The controller can only receive strings with a maximum length of 16 characters.  Any string longer than this will be truncated.

Examples:  
`PANS::UISystem::MessageController("Hello!");` _Prints `Hello!` to the master controller._  
`PANS::UISystem::MessageController("Hello!, true");` _Prints `Hello!` to the master controller._  
`PANS::UISystem::MessageController("Hello!, false");` _Prints `Hello!` to the partner controller._  

___

### MessageBrain
`MessageBrain(std::string text)`  
This function will print a properly formatted message to the V5 Brain screen.  It takes a single argument, `text`.  Pass any string and it will print to the brain.  
> The screen will display the last 10 messages sent.  
Note: there is no need to terminate the string or include line-endings.

Example:  
`PANS::UISystem::MessageBrain("Hello!");` _Prints `Hello!` to the brain._

___

### ClearBrain
`ClearBrain()`  
This function will clear the screen of the brain from all messages, rendering it completely black.  
Example:  
`PANS::UISystem::ClearBrain();`

___

### PrintRobotStatus
`PrintRobotStatus()`  
This function will print a message to the brain screen and the master controller that details the current state of the robot.  Because of the controller text size limits, different text will be used for each device.  

**Field Control and Enable/Disable Info:**  
Brain: `Field|On` or `Field|Off`  
Controller: `On` or `Off`  
**Mode Info:**  
Brain: `Auto` or `Opcontrol`  
Controller: `Aut` or `Drv`  
**Controller Connectivity Info:**  
Brain: `MasterOK` and sometimes `PartnerOK`  
Controller: `M` and sometimes `P`  
**Battery Level Info:**  
Brain: `50%,21°`  
Controller: `50%`  
> Battery temperatures are given in Celsius.

Example 1:  
`PANS::UISystem::PrintRobotStatus();`  
_The field is connected and robot is enabled, we are in the autonomous period, both controllers are connected, and the battery is at 87%, 22° C_  
Brain Output: `Field|On|Auto|MasterOK|PartnerOK|87%,22°`  
Controller Output: `On|Aut|M|P|87%` 

Example 2:  
`PANS::UISystem::PrintRobotStatus();`  
_The field is disconnected, we are in the driver control period, master controller is connected, and the battery is at 29%, 25° C_  
Brain Output: `Opcontrol|MasterOK|29%,25°`  
Controller Output: `Drv|M|29%` 

___

### ConfigDialog
`ConfigDialog(std::string title, std::string option0, void (*callback0)(), std::string option1, void (*callback1)())`   
This function will setup a dialog on the V5 Brain screen for configuration.  A title will appear at the top of the screen, with two buttons below.  Tap either button, and it will call a callback function, then shutdown the dialog.  While the dialog is running, it blocks all other code from running, but by pressing `X` on the master controller, it will shutdown early.  
Arguments:  
`std::string title`:  This is the title of the dialog screen, basically the question to be asked.  
`std::string option0`:  This is the text that will go in the left button.  
`void (*callback0)()`:  This is the function that will be executed if the left button is tapped.  
`std::string option1`:  This is the text that will go in the right button.  
`void (*callback1)()`:  This is the function that will be executed if the right button is tapped.  
> For the two function callbacks, simply define a function somewhere above this call, and pass in the name of the function, without parathesis.  
> The `void (*callback)()` stuff is just fancy syntax that means it wants the name of a function to execute.

Example:  
`void FirstOption()`  
`{`  
`   //do something like set a variable`  
`}`   
`void SecondOption()`  
`{`  
`   //do something like set a variable`  
`}`  
`PANS::UISystem::ConfigDialog("Which autonomous should we run?", "First One", FirstOption, "Second One", SecondOption);`  
This will make a dialog appear, asking `Which autonomous should we run?` with two buttons, one for the `First One`, and one for the `Second One`.  
If you tap on the left button, the dialog will close and the `FirstOption()` function will be executed.  
If you tap on the right button, the dialog will close and the `SecondOption()` function will be executed.  
___
___
___
## Advanced Functions
> Most users shouldn't use these!

### PrepareForRendering
`PrepareForRendering()`  
This function will setup the UISystem for object rendering.  After doing this it is necessary to call `StopRendering()` to restore normal functionality.  

___

### StopRendering
`StopRendering()`  
This function will shutdown the object rendering system and restore normal functionality to the UISystem.

___

### ClearRendering
`ClearRendering()`   
This function will clear all rendered objects from the screen.

___

### RenderObject
`RenderObject(int width, int height, int x, int y)`   
This function will render an object of given width, height, and x and y coordinates.  Before using this function it is necessary to call `PrepareForRendering()` to setup the UISystem.

___

### Initialize
`Initialize()`   
This function will setup the UISystem for use.  It is called automatically by `PANS::Core::Initialize()` and shouldn't be used manually except in edge cases.
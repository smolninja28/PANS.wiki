`#include "PANS/Core.hpp"`

This module contains basic information required to work with PANS, but has no functionality beyond setup.  
It has a single function to set up PANS.

Definition:

`ReturnResult Initialize(Controller controllerMaster);`

Example:


`Controller master = Controller(ControllerId::master);`  
`PANS::Core::Initialize(master);`


This method will initialize the core PANS data and returns its success.  
Pass the Okapi controller instance for the master controller.

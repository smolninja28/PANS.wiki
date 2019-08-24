### This page is not final and still in progress!

It's super easy to set up and start working with PANS!  
1. Place the `PANS` folder inside the `src` directory of your PROS project.  
2. In `main.h`, scroll down to line 35ish and make sure `#define PROS_USE_LITERALS` is uncommented.  
3. On line 42ish, make sure `#include "okapi/api.hpp` is uncommented.  
4. On line 56ish, make sure `using namespace okapi` is uncommented, and that `using namespace pros` and `using namespace pros::literals` are commented.  
5. In `initialize.cpp` in your project.
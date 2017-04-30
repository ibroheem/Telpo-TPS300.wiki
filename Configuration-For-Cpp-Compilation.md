Here, all necessary details needed for successful C++ code compilation for the device is looked into.

1. Make sure all the C library structs, variables, and functions in the TP_* are enclosed in extern "C" {}.
For example:
    `#include <TP_LCD.h>
    
    extern "C" {
        void TP_ClearScrn();
    }`
The C++ compilation is quite different from C's.
You must've noticed a lot of errors when compiling the C++ code even if the C++ compiler was used.

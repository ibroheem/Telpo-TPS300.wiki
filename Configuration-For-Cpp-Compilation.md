Here, all necessary details needed for successful C++ code compilation for the device is looked into.

1. Make sure all the C library structs, variables, and functions in the SDK headers are enclosed in extern "C" {}. Otherwise it won't work with C++, a lot of linking error will be generated.
For example:
    <pre>#include <TP_LCD.h>
    
    extern "C" {
        struct example {};
        void TP_ClearScrn();
        ....
        ....
    }</pre>

The C++ compilation is quite different from C's.
You must've noticed a lot of errors when compiling the C++ code even if the C++ compiler was used.

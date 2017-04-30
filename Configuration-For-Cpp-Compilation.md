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

<pre>To understand why this is necessary, <a href="http://stackoverflow.com/questions/1041866/in-c-source-what-is-the-effect-of-extern-c">Read this]</a>  
Lesson of the story: The C++ compilation is quite different from C's.</pre>

2. Making changes to the build files


There are two ways how to use Goldfish in your Project.

1. You can use the source code in your Project

2. Or you could use the compiled static library

## Running Goldfish via source code

Just download the source code via Github and include this in your Project 

```c++
#include <Goldfish/libGoldfish.h>
```

and add this to your CMakeLists.txt

```CMake
include_directories(Goldfish/include)

add_library(Goldfish STATIC Goldfish/libGoldfishString.cpp Goldfish/libGoldfishUtil.cpp Goldfish/libGoldfishLog.cpp Goldfish/libGoldfishBoolean.cpp Goldfish/libGoldfishTestSuit.cpp)
```

## Running Goldfish via static library

The static library is still **work in progress**

Just add the libGoldfish.a to your Project and use the CMakeLists.txt as an template and include this to your .cpp files when using Goldfish

```c++
#include <Goldfish/libGoldfish.h>
```
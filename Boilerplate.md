Fetch the vendor from the releases tab or clone the project and build it. In your main.cpp:
```cpp
// #define AZBT_OLS      // only if you want fitOLS
// #define AZBT_PARQUET  // only with Arrow/Parquet installed, C++20
#include "azbacktest.h"
```

To compile:
```
g++ -std=c++17 main.cpp -Iazbacktest -Iazbacktest/vendor/eigen -Iazbacktest/vendor/glfw/include -Lazbacktest/vendor/glfw/lib -lglfw3 -lopengl32 -lgdi32
```
Remove `-Iazbacktest/vendor/eigen` if you don't need `fitOLS`.
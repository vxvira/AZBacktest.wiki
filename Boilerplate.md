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

---

Below is an example template:
```cpp
#include "azbacktest.h"
#include <vector>

int main() {
    loadConfig(); // load the config.toml

    // TradeApi reads prices.back() as "the price right now", so this vector only
    // ever holds the bar being processed. indicator history is kept separately
    std::vector<double> prices;
    MarketData md(kCSVMapping.path);
    DataApi  dataApi(prices, 0.25, 0.50);
    TradeApi tradeApi(prices, 0.25, 0.50);

    int bar = 0;
    for (;;) {
        DataWindow window = dataApi.requestDataWindow(md, batchSize, timeframe);
        if (window.prices.empty()) break;
        for (std::size_t b = 0; b < window.prices.size(); b++, bar++) {
            // Actual strategy logic...
        }
    }
    showConsole("Console", skins::gilded);
}
```
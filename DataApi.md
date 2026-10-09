Start by defining your DataApi:
```cpp
DataApi da(std::vector<double> prices, float tickSz, float tickValue); 
```

The api exposes the following methods:
| Method   | Result  |
| -------- | ------- |
| requestDataWindow | returns a DataWindow object. Args below. |
| fetchEOF | a slow method to find the row count. Requires `int timeframe` and `int strideIncrement`. Not recommended for large files.  |
| overrideProcessedBars | change the current index to an arbitrary `int`    |
| getValue | Returns a string of the value held at `int row` and `int col` of the data CSV |

The args for requestDataWindow:
| Argument | Meaning |
| -------- | ------- |
| `MarketData& md` | MarketData struct. Build with `kCsvMapping.path` after running `loadConfig()`. |
| `int period` | How many bars/ticks to load |
| `int timeframe=0` | Measured in seconds; 0 means tick by tick. |
| `void (*whenUnknown)()=[](){}` | Callback for when volume is unclassifiable. |
| `int tickRes=1` | how many raw ticks get read (and discarded) between each kept tick, to downsample tick-by-tick data|

The DataWindow struct contains the following information:
```cpp
struct DataWindow {
    std::vector<double> prices;        // close
    std::vector<double> opens;
    std::vector<double> highs;
    std::vector<double> lows;
    std::vector<double> volumes;
    std::vector<double> executedBuys;  // volume that lifted the ask (buy aggressor)
    std::vector<double> executedSells; // volume that hit the bid (sell aggressor)
    std::vector<double> deltas;
    std::vector<double> restingBids;   // volume resting on the bid
    std::vector<double> restingAsks;   // volume resting on the ask
    std::vector<double> bidPrices;     // best bid price
    std::vector<double> askPrices;     // best ask price
    std::vector<long long> tsRecv;     // ts_recv, epoch seconds
    std::vector<long long> tsEvent;    // ts_event, epoch seconds, 0 when tsEventCol is -1
    std::vector<long long> tsEventNanos; // ts_event, epoch nanoseconds, 0 when tsEventCol is -1
    std::vector<long long> rowNumbers; // from rowNumberCol, 0 when not configured
    std::vector<const char*> action;
    std::vector<const char*> side; 
};
```

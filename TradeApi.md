Start by defining your TradeApi:
```cpp
TradeApi ta(std::vector<double> prices, float tickSz, float tickValue); 
```
Then in your mainloop, run:
```cpp
ta.tick(long long timestamp[b]) // see the previous page
```
The api exposes the following methods:
| Method   | Result  |
| -------- | ------- |
| openLong  | returns 1 if not in a long OR if in a long but trades can overlap |
| openShort | analogous to ta.openLong     |
| closeTrade    | no return value, closes the current open trade    |
| closeAll | meant to be called at end of data to ensure no dangling trades. No return. |
| tick | advances the open trades PnL and records an equity curve timestamp. Requires `long long timestamp` |
| returnTradesVector | returns all trade data (TradesInfo struct) |

As well as the following variables:
| Name | Definition |
| ---- | ---------- |
| inLong | bool, true if long | 
| inShort | bool, true if short |
| canOverlap | bool, set by user, if true multiple overlapping trades can be taken |
| lastEpochSec | long long, most recent timestamp fed into tick()

The TradesInfo struct contains the following information:
```cpp
class TradesInfo {
public:
    /// @brief result of a single closed trade, profit, win/loss, and when it closed
    /// gets pushed into `trades` when TradeApi closes a Trade
    struct tradeData {
        double profit = 0.0; // pts
        bool win = false;
        long long closeEpochSec = 0; // set by TradeApi on close
    };

    /// @brief every closed trade ends up here, PnlAnalytics reads it for the
    /// stats functions (returnWinrate, returnCumProfit, etc)
    std::vector<tradeData> trades;

    /// @brief timestamped equity snapshots (realized + open P&L), populated by
    /// TradeApi::tick() whenever a timestamp is fed in; consumed by
    /// PnlAnalytics::returnProfitOverTime for bucketing into bars
    std::vector<std::pair<long long, double>> equityCurve;
    double realizedProfit = 0.0;

    /// @brief which side a trade is on, flips the sign on P&L math
    enum class TradeDirection { Long, Short };
};
```
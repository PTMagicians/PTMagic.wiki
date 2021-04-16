### Specifying Coin-Pairs
Starting with PTM 2.5.9, settings in **setting.analyzer.json** that requires you to specify a coin (e.g., [IgnoredMarkets](https://github.com/PTMagicians/PTMagic/wiki/settings.analyzer#ignoredmarkets) or [AllowedMarkets](https://github.com/PTMagicians/PTMagic/wiki/settings.analyzer#allowedmarkets)) will match either the coin or the coin pair. This means users can continue to specify the market (eg., "BTCUSDT, ETHUSDT, LINKUSDT") or the coin name only ("BTC, ETH, LINK").  
* NOTE:  **When "Platform" is set to CoinMarketCap, the base currency should never be specified.**  Markets will always be priced against your "TrendCurrency."

### Analyzer Non-Numeric Values
In the PTM Analyzer, any PT parameters in PairsProperties, DCAProperties, or IndicatorProperties taking a non-numeric value (eg., "DEFAULT_sell_only_mode_enabled", "DEFAULT_buy_strategy_formula") should have their values defined within quotes. Example:

* "DEFAULT_sell_only_mode_enabled": "true",
* "DEFAULT_SO1_take_profit_target": "SB * 1.75",
* "DEFAULT_trailing_stop_loss_trigger_arm": "(SB * 1.5) + 0.5",
 

### Multiple instances of PT Magic
If you have more than one **Profit Trailer** bot, you also can install and start multiple instances of **PT Magic**.  Simply specify the different ports for you PT bots, and use different ports for your PTMagic monitors.

### Use PT Magic monitor for Profit Trailer Feeder
If you already use **Profit Trailer Feeder** and want **PT Magic** to act as an information dashboard only, you can run it in Testmode. See [this](https://github.com/PTMagicians/PT-Magic/issues/26) and [this](https://github.com/PTMagicians/PT-Magic/issues/22). **PT Magic** then will only collect summary data for the dashboard but will NOT change your settings (that would be Feeders job).  
However, please be aware that this may lead to occasional read errors from either add-on, or Profit Trailer itself. Although PT Magic won't write to files, it does read from them so if PT Feeder is currently writing to a file that PT Magic wants to read from, it will trigger errors.

### Start PT Magic with pm2
[See this post.](https://github.com/PTMagicians/PT-Magic/issues/41)

### Nginx Reverse Proxy Instructions with SSL/Basic Authentication
[See this post.](https://github.com/PTMagicians/PT-Magic/issues/52)

### Caddy Reverse Proxy Instructions with SSL/Basic Authentication
[See this post.](https://github.com/PTMagicians/PT-Magic/issues/69)


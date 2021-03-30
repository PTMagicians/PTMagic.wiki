### Specifying Coin-Pairs
Unlike Profit Trailer, your base currency is never defined in the PTM settings.  
Starting with PTM 2.5.8, settings in **setting.analyzer.json** that requires you to specify a coin (e.g., [IgnoredMarkets](https://github.com/PTMagicians/PTMagic/wiki/settings.analyzer#ignoredmarkets) or [AllowedMarkets](https://github.com/PTMagicians/PTMagic/wiki/settings.analyzer#allowedmarkets)) will try to match the beginning of the coin pair. This means users do not need to specify the market -- rather than "BTCUSDT, ETHUSDT, LINKUSDT" only "BTC, ETH, LINK" is necessary.  

When specifying coin pairs in Market Trends, where "Platform" is set to CoinMarketCap, the base currency should never be specified.  Markets will always be priced against your "TrendCurrency."

**IMPORTANT NOTE: Any coin starting with with the same sub-string specified will match!** If the user specifies "AUX," coins named "AUXA" and "AUXZ" will also match. While there don't seem to be any coins currently whose name is a subset of another coin, it is always a future possibility. In such cases the full coin pair, e.g., "AUXUSDT" should be specified to avoid any ambiguity.  When specifying the full coin pair, you should follow **your exchange's accepted style**: "VENBTC" or  "VEN_BTC" or "VEN-BTC" .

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


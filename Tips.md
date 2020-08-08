### Specifying Coin-Pairs
Unlike Profit Trailer, your base currency is never defined in the PTM settings.  Therefore, any setting in **setting.analyzer.json** that requires you to specify a coin (e.g., [IgnoredMarkets](https://github.com/PTMagicians/PTMagic/wiki/settings.analyzer#ignoredmarkets) or [AllowedMarkets](https://github.com/PTMagicians/PTMagic/wiki/settings.analyzer#allowedmarkets)) requires that you specify the complete pair, according to **your exchange's accepted style**.  For example: "IgnoredMarkets": "VENBTC, HSRBTC, RPXBTC" 

### Multiple instances of PT Magic
If you have more than one **Profit Trailer** bot, you also can install and start multiple instances of **PT Magic**.  Simply specify the different ports for you PT bots, and use different ports for your PTMagic monitors.

### Use PT Magic monitor for Profit Trailer Feeder
If you already use **Profit Trailer Feeder** and want **PT Magic** to act as an information dashboard only you can run it in Testmode. See [this](https://github.com/PTMagicians/PT-Magic/issues/26) and [this](https://github.com/PTMagicians/PT-Magic/issues/22). **PT Magic** then will only collect summary data for the dashboard but will NOT change your settings (that would be Feeders job).  
However, please be aware that this may lead to errors firing from either addon or Profit Trailer itself. Although PT Magic won't write to files, it does read from them so in case for example PT Feeder is currently writing to a file that PT Magic wants to read from, it will trigger errors.

### Start PT Magic with pm2
[See this post.](https://github.com/PTMagicians/PT-Magic/issues/41)

### Nginx Reverse Proxy Instructions with SSL/Basic Authentication
[See this post.](https://github.com/PTMagicians/PT-Magic/issues/52)

### Caddy Reverse Proxy Instructions with SSL/Basic Authentication
[See this post.](https://github.com/PTMagicians/PT-Magic/issues/69)

### OMG I forgot my password! Will I ever see the PT Magic Monitor again? :(
Relax! Just delete the file "settings.secure.json" in your "PTMagic" folder. You will be asked to create a new password as soon as you call the monitor website again.

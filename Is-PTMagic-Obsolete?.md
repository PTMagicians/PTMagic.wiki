With the **release of Profit Trailer 2.4**, a few people have expressed the opinion that third-party tools such as PT Magic are no longer valuable.  This couldn't be further from the truth.

While the addition of the ability to switch between "Bear," "Bull," and "Normal," settings in Profit Trailer is a welcome addition, it can hardly match the **robust abilities of PT Magic**.

**PT Magic** does not simply switch between a few pre-defined settings.

## Versatile and Powerful

PT Magic can be used to switch settings based on market conditions, but it does this in a much more powerful and versatile way.  With PT Magic you are **not limited to three market conditions**, arbitrarily defined by a simple 24-hour trend.  You can create as many settings you need, and use **any combination of trends** across **any combination of time-frames**.

For example, you can define **any time-frame you choose**: 15-minute, 1-hour, 6-hour, 24-hour, 3-day, 30-day, etc., and trigger settings changes based on a **combination of those time-frames**.  So, if multiple short-term trends are down, but the longer-term trends are up, you might switch to an "IncomingBear" strategy.  If the trends across all your timeframes are negative, you might switch to a "SuperBear" strategy.  If multiple timeframes are ranging between -1% and +1%, you might switch to a "Sideways" strategy.  Or, if the long-term trends are negative, but the short-term trends are positive, you might switch to a "BullTrap" or "IncomingBull" strategy.  There are **no limits to the number of time-frames and market conditions** you can define and analyze.  And for each of these, you can create a customized global setting.

## Coin-Specific Settings

But the real power of PT Magic is its ability to **analyze and define strategies for individual coins**.  Every setting in Profit Trailer that is preceded by DEFAULT_, is a setting which can be used as a coin-specific setting.  Using PT Magic you can create as many **Single Market Settings** as you wish, and apply a complete set of coin-specific settings to a single coin.  Analyzing the behavior each individual coin, using **any combination of trends you choose**, you might define settings such as "LongTermDownTrend," "ShortTermUpTrend," "Pumped," or "Tanking," which apply a completely different set of strategies, indicators, and values, to be used when deciding to buy, sell, DCA, or move a coin to pending -- or anything else that can be done with Profit Trailer's coin-specific settings.  Some people have found that switching Global Settings based on overall market trends no longer necessary, and prefer to focus on only using Single Market Settings to analyze trends at the level of individual coins only.

## Offset Percentages

One of the best ways to adjust Profit Trailer settings based on changing market conditions, is to use PT Magic's OFFSETPERCENT feature.  Rather than writing completely new settings and values for every market condition you specify, you can simply **increase or decrease the values of those settings by percentages**.  

For example, you may be using a LOWBB strategy for buys.  During a downtrend, PT Magic triggers your "Bear" setting and reduces your LOWW buy strategy value by 10% from 40, to 30.  Or it might decrease your initial buy value by 50%.  Conversely, during an uptrend you might want to increase this value by 25%, and increase your initial buy, by 25%.  It is possible to use an OFFSETPERCENT with any Profit Trailer setting that uses a numerical value.

This has two advantages.  

First, it means **you don't have to worry about adjusting individual values for every setting** in PT Magic when tweaking and adjusting your settings.  LOWBB 30 in your sideways settings, LOWBB 10 in your bear settings, LOWBB 50 in your bull settings, LOWBB 0 for any coin in a long-term downtrend, LOWBB 40 for a coin in a long-term uptrend, etc...  This all adds up to a lot of tedious work anytime you are tweaking your strategy values.  Instead, you specify an OFFSETPERCENT in your PT Magic global and coin-specific settings, and you only have to adjust your LOWBB value in a single place -- your PAIRS settings file -- and it will affect every PT Magic setting that adjusts that value using OFFSETPERCENT.

Secondly, **coin-specific OFFSETPERCENTAGEs stack with your global market OFFSETPERCENTAGEs**.  For example, if you have a global market setting for a bearish market trend that reduces your initial buy amount by 50%, and you have a single market setting for an uptrending coin that increases the initial buy amount by 25%, then the value is first reduced 50%, and that result is increased 25%.  So, your global setting during a bearish market reduces your initial buy from $100 to $50, but up-trending coins would have an initial buy value of $62.50.  

This approach works for every setting you can adjust with PT Magic, so that global market trends and coin-specific trends work together to create **more finely-tuned and responsive settings** for each coin.  It allows your bot to take both the global market trends and the coin-specific trends into account when deciding when to buy or sell a coin.  Your bot won't accidentally buy a downtrending coin in an uptrending market, and won't miss out on uptrending coins in a downtrending market.  All the while, it makes your life easier, since you **only have to adjust one number, in one place**, to tweak your strategies across all possible settings.

## No Limits

What PT Magic can do, is really only limited by what the user can imagine and successfully implement.  You can create a system of strategies for your bot that are a simple, or as complex, as you like.  PT Magic unleashes a whole new layer of possibilities when using Profit Trailer.
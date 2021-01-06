As some people may get confused by the variables called _MinChange_ and _MaxChange_ in our triggers in [settings-analyzer.json](https://github.com/PTMagicians/PTMagic/wiki/settings.analyzer) we want to explain these two variables and give some usage examples.

In general _MinChange_ and _MaxChange_ are working as limits for our triggers.  It is easy to get confused by the names of the settings.  MinChange means anything above the value will trigger, while MaxChange means anything below the value will trigger.  Think of it this way: MaxChange = "what is the maximum allowed for the trigger to be true," or in other words, MaxChange = "what is the maximum allowed before the trigger is NOT true."   The reverse is true for MinChange.

Here is an example taken from our default settings of PT Magic for the global setting "BearSighted".

**Example:**  
```
"TriggerConnection": "AND",
"Triggers": [
          {
            "MarketTrendName": "Exchange1h",
            "MaxChange": 1
          },
          {
            "MarketTrendName": "Exchange12h",
            "MaxChange": 0
          },
          {
            "MarketTrendName": "Exchange24h",
            "MaxChange": -1,
            "MinChange": -3
          }
        ],
```

Consider the trigger for the trend "Exchange24h". As you can see, _MinChange_ is set to -3% and _MaxChange_ is set to -1%. So the "bracket" for this trigger to be matched is from -3% up to -1%.  

This means that whenever the overall trend for "Exchange24h" is between -3% and -1% it will match this trigger.

**Examples for Exchange24h**
```
Exchange24h trend is at -2.5% => Match!
Exchange24h trend is at -1.1% => Match!
Exchange24h trend is at -0.9% => NO Match!
Exchange24h trend is at -5% => NO Match!
```

Pretty simple, right?

Ok so let's stick to the example shown above and see when all triggers will match:  

**Example 1**
```
Exchange1h trend is at -0.5% => Match!
Exchange12h trend is at -0.75% => Match!
Exchange24h trend is at -2.5% => Match!
```
_Result:_ Match!

**Example 2**
```
Exchange1h trend is at 0.9% => Match!
Exchange12h trend is at -15% => Match!
Exchange24h trend is at -2.5% => Match!
```
_Result:_ Match!

**Example 2**
```
Exchange1h trend is at 1.5% => NO Match!
Exchange12h trend is at -1% => Match!
Exchange24h trend is at -2.5% => Match!
```
_Result:_ NO Match!

**Example 3**
```
Exchange1h trend is at -1% => Match!
Exchange12h trend is at -1% => Match!
Exchange24h trend is at -5% => NO Match!
```
_Result:_ NO Match!
To be able to better suit your settings for a fast reacting market and especially to protect your bot from buying unwanted stuff you may define "Off Triggers" for your Single Market Settings (SMS).  

These Off Triggers work in a similar way as you already know it from PT Magic's triggers, just to turn off a single market setting based on market conditions.

**Example 1:**  
![image](https://user-images.githubusercontent.com/8308141/38307561-5ffdee28-3814-11e8-8d56-0bd9902fa535.png)  
In this example, the SMS Freefall Block will get triggered when the coin falls to a trend below -5% within one hour. Usually this setting would get removed from your PT properties as soon as the trigger is no longer matched, so for example when the trend for 1 hour is at -4.9%.  

But sometimes you want to keep this setting active for a longer period of time or until the trend truly recovers and that's where the new Off Triggers come into play.  

In the example shwn above, the setting will ONLY get removed from your properties if the trend has a minimum 3% upwards trend since the trigger got matched (so basically recovered by 3%) OR the setting was active for more than 24h, assuming the coin settled at the new price already.

Furthermore you can specify for your Single Market Settings if you want to refresh the triggered values or not when the setting gets triggered over and over again to make sure it catches the last time it got activated.

**Example 2:**  
![image](https://user-images.githubusercontent.com/8308141/38324647-35ec2e74-3841-11e8-84c7-ab1ae981ee21.png)  
This example demonstrates how it would work on the SMS for PumpNDumpProtection.  

So in this case you "PnD-Protect" settings would get applied to the coin when the triggers are matched and would stay active until one of the following triggers is matched (OR connected):
- -3% trend or below that for 1h relative to the trigger (pumped) price
- -3% trend or below that for 12h relative to the trigger (pumped) price
- -3% trend or below that for 24h relative to the trigger (pumped) price
- The setting was active for more than 72 hours (3 days)

This means that after a pump, your protection will stay active until the price recovered (downwards) relative to the pump OR you assume it settled at a new, higher price after 3 days.  
Of course you may change the values in here to suit your personal needs of protection.
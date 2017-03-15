Call this method to initialize using the **game key** and **secret key** for your game. 

``` lua
// Initialize
ga_initialize("[game key]", "[secret key]");
``` 

>:bulb:  
> Don't have any keys yet?<br>
> Head over [here](http://go.gameanalytics.com/signup) and register your game at the GameAnalytics website!

&nbsp;

Below is a common example of the code placed in the **Creation code** of a room.

``` lua  
// ... other code from your project ...

ga_setEnabledInfoLog(true);
ga_setEnabledVerboseLog(true);
    
ga_configureBuild("0.10");

{
    var array = ga_array("gems", "gold");
    ga_configureAvailableResourceCurrencies(array);
}
{
    var array = ga_array("boost", "lives");
    ga_configureAvailableResourceItemTypes(array);
}
{
    var array = ga_array("ninja", "samurai");
    ga_configureAvailableCustomDimensions01(array);
}
{
    var array = ga_array("whale", "dolphin");
    ga_configureAvailableCustomDimensions02(array);
}
{
    var array = ga_array("horde", "alliance");
    ga_configureAvailableCustomDimensions03(array);
}
    
ga_initialize("[game key]", "[secret key]");
```

&nbsp;

[**NEXT &nbsp;→**](About Events)
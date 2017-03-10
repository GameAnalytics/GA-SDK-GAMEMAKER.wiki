During the game it is possible to set information about your users that will then be annotated to all other events.

* gender
* Facebook ID
* birthyear (age)

> :information_source:<br>
> These user values will persist cross session/game-launch.<br>
> Set them to nil to reset.

<br>
Set gender.
``` lua
ga_setGender(GA_GENDER_FEMALE);
```

Set birthyear.
``` lua
ga_setBirthYear(1980);
```

Set Facebook ID.
``` lua
ga_setFacebookId("123456789012345");
```

<br>

Field        | Type     | Description | Example 
:------------| :------- | :------------- | :---------
gender       | string   | Gender of player. | GA_GENDER_FEMALE,  GA_GENDER_MALE
birthYear    | integer   | The year the player was born. | 1980
facebookId   | string   | Facebook Id of the player. | 123456789012345

<!--
<br>
> :information_source:  
> Read more about user information [here](www.gameanalytics.com)
-->
<br><br>
[**NEXT &nbsp;→**](Debugging)
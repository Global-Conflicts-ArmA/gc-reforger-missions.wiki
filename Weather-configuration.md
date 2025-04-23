# Adjusting time/weather in the editor

You can do this using the tool with the Cloud button in the top.
Editor time/weather is adjusted seperately from the actual mission, so this is only temporary.

# Adjusting time/weather in the mission

1. Select your gamemode prefab
2. Find the SCR_TimeAndWeatherHandlerComponent.
3. Edit it to your liking.

- If you just want to set the time or enable weather randomization, you can do this directly there.
- If you want to set a specific weather, tick "use predefine starting time and weather" and add an entry to "starting weather and time".
- Weather preset name refers to a weather state from the terrains weather config. Vanilla states are ```Clear```, ```Cloudy```, ```Overcast``` and ```Rainy```.
- We currently use the [Atmospheric Weather mod](https://reforger.armaplatform.com/workshop/64ED6553B8AF6B62-AtmosphericWeatherMod), it has additional weather states. You can look them up in WeatherStates.conf, which it overrides with the new states.
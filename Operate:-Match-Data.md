The match data tab contains information related to the current series of games.
This is all currently hots-specific. 

![Match Setup tab](https://i.imgur.com/t8xgPi3.png)

## Match Setup
* **Best Of** - Number of games in the series. Changing this value will cause the Game 1, Game 2, etc. segments to adjust to fit the length of the series.
* **Best of Text Override** - If there's not really a series happening, or if you want to display other info, type something into this box. This will override the default display in the `in-game.html` overlay.
* **Map Pool** - Select any number of maps to display on the `map-select.html` overlay using this dropdown. This dropdown toggles maps on and off, and displays the number of selected maps in the dropdown text. I recommend using 9 maps, but the overlay can scale to fit any number of maps.
* **Load Preset Pool** - Loads a pre-defined set of maps for the map pool.
* **Map Bans** - Usually, each team gets to ban a map. Select which maps they banned here. If you need more than one ban, submit an issue here and I'll see what I can do.

## Game Setup
* **Map** - Which map was picked. Note that you can pick a map that's not in the pool, but the display on the `map-select.html` screen will not be able to highlight it in the tiles. It won't break the app though.
* **Picked By** - Which team picked the map
* **Winner** - Which team won the map
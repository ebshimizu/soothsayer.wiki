Different games have different overlay support. The tool was initially developed to only support Heroes of the Storm casts, so some files that have no prefix are specific to hots (`map-select.html` for instance). Post `v1.1.0`, game-speciifc `obs-src` html files will be marked with a game prefix to indicate where they should be used.

You should select which game you are casting by using the menu in the top left of the app.

* Heroes of the Storm
  * Supported overlays: all
* Super Smash Bros Ultimate
  * Supported overlays: `in-game`, `caster-frame`, `caster-single-frame`, `blue-team-logo`, `red-team-logo`

Want more games? Feel free to submit a PR!
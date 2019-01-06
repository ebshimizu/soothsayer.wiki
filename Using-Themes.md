## What's a Theme?

A theme specifies the look of a set of overlays. You add them to a location of your choice, and then tell Soothsayer where to find them.

## Installing Themes

### Where can I get themes?

You might notice that the public build for the caster tool doesn't include any themes beyond the base
examples (many of which are pretty rough). Currently, theme development has been supported by
the [Casters for Hire Discord](https://discord.gg/H3DEyST). Hop on in there to get more info about
the tool and currently available themes.

## Writing Themes

To create a theme for Soothsayer, all you need to do is create a folder with a `theme.json` file. This file requires the following schema:

```
{
  "name": [required: string],
  "version": [required: string],
  "author": [required: string],
  "folderName" : [required: string],
  "description" : [optional: string],
  "links" : {
    // object with optional fields, none are urls
    "twitter" : [string, handle without @],
    "twitch" : [string, username],
    "discord" : [string],
    "telegram" : [string, handle without @],
    "github" : [string, username],
    "kofi" : [string, username]
  }
}
```

`folderName` must be the name of the folder containing `theme.json`. Themes may override any CSS properties defined in the `obs_src` html files by creating a css file to replace one of the default `src/obs_src/css` files. You must name the theme css file the same as one of the default css files, and you must place it in a `css` folder in your theme directory. If you do not do this, the system will be unable to properly load your theme.

Your theme directory structure should look like this:
```
my-theme
  theme.json
  /css
  /images
  ...
```

At this time, themes may not provide js override files.

A list of which css files affect which files can be found here.
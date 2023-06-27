This tutorial involves how you can make your own custom dark world towers with a very simple step.

## Prerequisites:
+ [Ogmo Editor 3](https://github.com/Ogmo-Editor-3/OgmoEditor3-CE) for map making.

There's a reason why we didn't use the built-in map editor, and you will probably guess why that's the case. If you don't know why, it's simply just have a limited features.

## Mod setup:
You will first have to create your own mod's metadata inside of your `Mods` folder. The `Mods` folder should automatically be created if FortRise installation is correct and has run once.

Inside of your `Mods` folder, create your own folder that represent the name of your level. Example: `MyAwesomeTower`.

Create a text file, and rename it to `meta.json`. Please, ensure that there is no `.txt` extension.

Open `meta.json` file in any text editor you want to use.

This file is used to tell FortRise that this mod in fact exists, and can have its name, version and the author of the mod. The file should look like this:
```json
{
   "name": "MyAwesomeTower",
   "version": "1.0.0",
   "author": "You",
   "description": "This tower is awesome!"
}
```

After you setup the metadata for you mods, create a folder name `Content`, and inside of it, create another folder name `Levels`, and inside of it, create another folder name `DarkWorld`.

Your file hierarchy should look like this:
```
TowerFall
L Mods
  L MyAwesomeTower
    L meta.json
      Content
      L Levels
        L DarkWorld
```

### Alternatives:
Alternatively, if you don't want to make a tower pack, and instead just a basic one with limited functionality. 
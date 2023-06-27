This tutorial involves how you can make your own custom dark world towers with a very simple step.

## Prerequisites:
+ [Ogmo Editor 3](https://github.com/Ogmo-Editor-3/OgmoEditor3-CE) for map making.

There's a reason why we didn't use the official map editor, and you will probably guess why that's the case. If you don't know why, it's simply just have a limited features.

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
Alternatively, if you don't want to make a tower pack, and instead just a basic one with limited functionality. You can just put the level inside of `Content/Mod/Adventure/Levels/DarkWorld`. It loaded it as global levels instead.

## Setting up Ogmo Editor
Download the TowerFall Ogmo project, and launch Ogmo Editor. Inside of the editor, Open Project and choose the the project that you've downloaded. You will be entered into an editor with 320x240 space, **DO NOT RESIZE IT** (unless if it's for Wider Set which is 420x240) and has two folders called `icon` and `tilesets`.

In the folder below the `Unsaved Levels` right-click and create a new subfolder. You will be creating the level inside of that folder.
![image](https://github.com/Terria-K/FortRise/assets/86240437/9b4f17cb-f146-4db9-9a34-1a7bcb6dd159)

## Creating a level
Make sure the level has proper formatting, in which case, name your level in standard naming like how the Devs name their levels. For instance, name your first level with `00.json`. It will automatically be selected after you create the level file.

## Add Solids and Background Tiles
To add some solid tiles, click on the `SOLIDS` layer at the top left, and for adding background tiles, click on `BG` (BG and BGTiles are different, it uses the same tileset, but different functionality). These two tiles uses auto tiling, so you don't have to worry about the texture at all. There is no symmetry tool like how you expect on the official one, but this is the cost we have to deal with for now. 

## BG Tiles and Solid Tiles
BG Tiles and Solid Tiles are quite different from the two. It uses individual tilesets and it doesn't use any auto tiling at all but manual placement of tiles. It's good for using it as a decoration instead.

![image](https://github.com/Terria-K/FortRise/assets/86240437/2c89a354-d96c-4312-b9d6-fc41d04f416b)


## Add Players, and Portals
Go to the `ENTITIES` layer and in the right side of the screen, you will see the entities with TowerFall tags. You can make your own entity, however you need some coding for it to spawn. To add a player spawn point, just press the PlayerSpawn the and click on the screen. You will notice that it spawn and you can drag it around.

Spawn a Spawner, so that the enemies can be spawned. Note that, there are three types of enemies that spawn on Spawner, in which case:
+ `Land Enemies` - An enemies that spawn on Spawner that is almost touching the ground.
+ `Flying Enemies` - An enemies that spawn on Spawner that is not touching any ground.
+ `Node Enemies` - An enemies that spawn on Spawner with the nodes.
+ `All Enemies` - An enemies that spawn on Spawner in all of these criteria.
If all of them is missing, the level will crashes. So you better check if enemies are valid.

## Nodes
To create a node from Spawners or other entities with a nodes. Press this button ![image](https://github.com/Terria-K/FortRise/assets/86240437/fe9e5544-7bf0-4d8a-b8e9-fde1134c6d61), or in your keyboard , press `5`.

Then click and drag to adjust the nodes. For Spawner, the entities will follow the nodes, example for that is the Ghost, Crystals, and Elementals enemies.

## Portal to the next level
After you touch up this level, spawn an EndlessPortal in the middle (it can be anywhere though). And this portal will appear once the level is finished and proceed to the next level. So you will going to create a new level to be able to work as well. And for that, you will create another level called `01.json`.

Here is what the level look so far:
![image](https://github.com/Terria-K/FortRise/assets/86240437/852d7451-f68c-455f-8a53-3e4361c0c264)



If you're asking why it is lacking some level properties. How will I add enemies? How will I add waves? These questions will be answered later. But for now, let's focus on level editing.

## TODO
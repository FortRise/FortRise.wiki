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
   "name": "Author.MyAwesomeTower",
   "version": "1.0.0",
   "author": "You",
   "description": "This tower is awesome!"
}
```

After you setup the metadata for you mods, create a folder name `Content`, and inside of it, create another folder name `Levels`, and inside of it, create another folder name `DarkWorld`.

Your file hierarchy should look like this:
```
FortRise
L Mods
  L MyAwesomeTower
    L meta.json
      Content
      L Levels
        L DarkWorld
```

### Alternatives:
Alternatively, if you don't want to make a tower pack, and instead just a basic one with limited functionality. You can just put the level inside of `Content/Mod/Adventure/DarkWorld`. It loaded it as global levels instead.

## Setting up Ogmo Editor
Download the [TowerFall Ogmo project](https://gamebanana.com/tools/13624) from Gamebanana, and launch Ogmo Editor. Inside of the editor, Open Project and choose the the project that you've downloaded. You will be entered into an editor with 320x240 space, **DO NOT RESIZE IT** (unless if it's for Wider Set which is 420x240) and has two folders called `icon` and `tilesets`.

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
+ `Ground Enemies` - An enemies that spawn on Spawner that is almost touching the ground.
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


If you're asking why it is lacking some level properties. How will I add enemies? How will I add waves? Well, we will answer these questions in this next step.

## Creating a Tower's Data
To have the data setup in your tower, create `tower.xml` inside of the folder where your levels are in. (You cannot open it in Ogmo Editor, do it in your text editor). Open that file and edit it.

First off, you will have to setup your level with some extra metadata and themes.
```xml
<tower>
 <author>You</author>
 <theme>
  <Name>YOURTOWERNAME</Name>
  <Icon>flight</Icon>
  <TowerType>Normal</TowerType>
  <MapPosition x="308" y="90"/>
  <Music>Flight</Music>
  <DarknessOpacity>0.15</DarknessOpacity>
  <Wind>1</Wind>
  <Tileset>Flight</Tileset>
  <BGTileset>FlightBG</BGTileset>
  <Lanterns>DayMountainTorch</Lanterns>
  <DrillParticleColor>DCF68D</DrillParticleColor>
  <CrackedBlockColor>DCF68D</CrackedBlockColor>
  <Background>Flight</Background>
  <PlayerInvisibility>
    <Green>1</Green>
    <Blue>0</Blue>
    <Pink>0</Pink>
    <Orange>0</Orange>
    <White>0</White>
    <Yellow>0</Yellow>
    <Cyan>0</Cyan>
    <Purple>1</Purple>
    <Red>0</Red>
  </PlayerInvisibility>
 </theme>

  ...
</tower>
```
This is your Tower's data, it will be loaded in game and change how your tower will going to look like, and how your wave and enemies ruleset will behave. Instead of loading the ThemeData separately, we inline them instead. It is still similar data to the official one, except that we made it so we don't need to create more files.

(For now, you can have a look on GameData, I will make a resources for Theme TowerData soon).

We used the Flight Theme in this case, and it should look like a Flight theme.

## Waves
To create a waves in your Tower, first off, create four elements representing the difficulty and a time (we probably don't know what this does):
```xml
<tower>
  ...
  <normal>

  </normal>
  <hardcore>

  </hardcore>
  <legendary>
  
  </legendary>

  <time>
   <base>300</base>
   <add>40</add>
  </time>
</tower>
```

Inside of any of those difficulties are a set of levels.
```xml
<level>
 <file>0</file>
 <enemySet>Normal</enemySet>
 <difficulty>1</difficulty>
 <waves>2</waves>
 <treasure>Arrows</treasure>
</level>
```

The `file` represents the index of the level, this is why it's better to name your level with this format `xx.json` to easily identify the index of the level. The `enemySet` which we will talk about later, is the enemy ruleset used in this level. The `difficulty` which enemies are going to spawn in this level, desired by the ruleset. The `waves` on how many waves the level last. The higher the waves, the longer the level. And the `treasure` which you can ignore, but this will spawn the item you want to spawn in the level.

This however is a sequence of level and can be repeatedly made until you can now make a final level with the boss.
```xml
<level>
 <file>2</file>
 <boss>0</boss>
 <treasure>Arrows</treasure>
</level>
```
Some boss may have some specific entities requirements. If the requirements are not met, it will crashes the game.

Do it in all of the difficulties as well.

## Enemy Set
The enemy set which acts like collection of enemies, you can spawn these set in your levels within the given difficulty and spawn criteria.

```xml
<tower>
  ...
  <enemies>
   <set id="Normal">
      <spawn>
        <enemy>Slime</enemy>
        <type>Ground</type>
        <delay>75</delay>
        <difficulty>0</difficulty>
        <weight>1.0</weight>
      </spawn>

      <spawn>
        <enemy>Ghost</enemy>
        <type>Nodes</type>
        <delay>75</delay>
        <difficulty>0</difficulty>
        <weight>1.0</weight>
      </spawn>

     <spawn>
        <enemy>Crow</enemy>
        <type>Air</type>
        <delay>75</delay>
        <difficulty>1</difficulty>
        <weight>0.6</weight>
      </spawn>

     <spawn>
        <enemy>Skeleton</enemy>
        <type>All</type>
        <delay>75</delay>
        <difficulty>2</difficulty>
        <weight>0.2</weight>
      </spawn>
   </set>
  </enemies>
</tower>
```

The enemy set has an `id` which is an identifier that will be used by the levels. Inside of it are the collections of enemies that can spawn.

The `enemy` is a name of an enemy that will spawn in this ruleset. The `type` is a criteria where it will spawn given in the specific portals spawn. The `delay` on how fast it is to spawn in a single portal wave. The `difficulty` is the way to make limit the way it spawn in some levels that has a lower difficulty, it will only spawn that enemy when the certain difficulty is reached but sometimes, it will spawn rarely, even though it is not reached yet. The `weight` is the chances of how frequent it is to spawn in a single portal wave.

The whole `tower.xml`:
```
<tower>
 <author>You</author>
 <theme>
  <Name>YOURTOWERNAME</Name>
  <Icon>flight</Icon>
  <TowerType>Normal</TowerType>
  <MapPosition x="308" y="90"/>
  <Music>Flight</Music>
  <DarknessOpacity>0.15</DarknessOpacity>
  <Wind>1</Wind>
  <Tileset>Flight</Tileset>
  <BGTileset>FlightBG</BGTileset>
  <Lanterns>DayMountainTorch</Lanterns>
  <DrillParticleColor>DCF68D</DrillParticleColor>
  <CrackedBlockColor>DCF68D</CrackedBlockColor>
  <Background>Flight</Background>
  <PlayerInvisibility>
    <Green>1</Green>
    <Blue>0</Blue>
    <Pink>0</Pink>
    <Orange>0</Orange>
    <White>0</White>
    <Yellow>0</Yellow>
    <Cyan>0</Cyan>
    <Purple>1</Purple>
    <Red>0</Red>
  </PlayerInvisibility>
 </theme>

  <normal>
   <level>
    <file>0</file>
    <enemySet>Normal</enemySet>
    <difficulty>1</difficulty>
    <waves>2</waves>
    <treasure>Arrows</treasure>
   </level>

   <level>
    <file>1</file>
    <enemySet>Normal</enemySet>
    <difficulty>1</difficulty>
    <waves>3</waves>
   </level>

   <level>
    <file>2</file>
    <boss>0</boss>
    <treasure>Arrows</treasure>
   </level>
  </normal>
  <hardcore>
   <level>
    <file>0</file>
    <enemySet>Normal</enemySet>
    <difficulty>2</difficulty>
    <waves>2</waves>
    <treasure>Arrows</treasure>
   </level>

   <level>
    <file>1</file>
    <enemySet>Normal</enemySet>
    <difficulty>1</difficulty>
    <waves>4</waves>
   </level>

   <level>
    <file>2</file>
    <boss>0</boss>
    <treasure>Arrows</treasure>
   </level>
  </hardcore>
  <legendary>
   <level>
    <file>0</file>
    <enemySet>Normal</enemySet>
    <difficulty>2</difficulty>
    <waves>2</waves>
    <treasure>Arrows</treasure>
   </level>

   <level>
    <file>1</file>
    <enemySet>Normal</enemySet>
    <difficulty>1</difficulty>
    <waves>4</waves>
   </level>

   <level>
    <file>2</file>
    <boss>0</boss>
    <treasure>Arrows</treasure>
   </level>
  </legendary>

  <time>
   <base>300</base>
   <add>40</add>
  </time>

  <enemies>
   <set id="Normal">
      <spawn>
        <enemy>Slime</enemy>
        <type>Ground</type>
        <delay>75</delay>
        <difficulty>0</difficulty>
        <weight>1.0</weight>
      </spawn>

      <spawn>
        <enemy>Ghost</enemy>
        <type>Nodes</type>
        <delay>75</delay>
        <difficulty>0</difficulty>
        <weight>1.0</weight>
      </spawn>

     <spawn>
        <enemy>Crow</enemy>
        <type>Air</type>
        <delay>75</delay>
        <difficulty>1</difficulty>
        <weight>0.6</weight>
      </spawn>

     <spawn>
        <enemy>Skeleton</enemy>
        <type>All</type>
        <delay>75</delay>
        <difficulty>2</difficulty>
        <weight>0.2</weight>
      </spawn>
   </set>
  </enemies>
</tower>
```

## Packing up the levels
To pack up the levels, you simply put the folder that contains the levels and `tower.xml` in it in your `Mods/Content/Levels/DarkWorld` folder. Rename it with the following format: `00 - FirstTowerName`. Or alternatively in `Content/Mods/Adventure/DarkWorld`.
![image](https://github.com/Terria-K/FortRise/assets/86240437/074b90e8-20b9-461a-95f1-4bf66870bfd0)


## Play your levels
To play the level, launch TowerFall, go to DarkWorld, press the Workshop like button, press the Category button and select your mod name. Press your Tower, select any difficulty and play!
![image](https://github.com/Terria-K/FortRise/assets/86240437/f12603ca-f4bb-4245-8926-f6ac1ea6ac13)

You can now see what your levels look like and enjoy it!
![image](https://github.com/Terria-K/FortRise/assets/86240437/444754c6-4f77-4089-877c-780e1fe744e3)



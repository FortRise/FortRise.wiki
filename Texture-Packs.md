# Setup
Create the folder called `VanillaAtlas` inside of the `Content` folder. You also had to create the `Content` folder if you don't have one.
```
TowerFall
L Mods
  L ExampleMod
    L Content
       L VanillaAtlas
      meta.json
```

# Replacing Texture Atlas
Since FortRise uses an atlas to load an image to the game, you also had to do this as well. There is a tool called [cluttered](https://github.com/Terria-K/cluttered) to help you out in this situation.

For setting up an atlas, you must match the name of your atlas file base of the original name of the TowerFall's atlas file as well which is: 
+ `atlas.png`, `atlas.xml` - For gameplay and some stuffs.
+ `menuAtlas.png`, `menuAtlas.xml` - For menu stuffs.
+ `bgAtlas.png`, `bgAtlas.xml` - For background stuffs.

You must match the name of your SubTexture inside of your atlas to the name of the TowerFall's SubTexture inside of its atlas:
```xml
<!-- Vanilla/atlas.xml -->
<TextureAtlas>
  <SubTexture name="aimers/blue" x="0" y="0" width="30" height="10"/>
</TextureAtlas>
```
Notice that the name of the SubTexture is `aimers/blue` which is identical to the first atlas.xml in the Vanilla, but has a different position. That `aimers/blue` will be replaced into your texture according to your atlas coordinate.

# Tagged Replacement
There is also a feature called Tagged Textures which can replace textures according to what tags does the level has. There is 8 possible tags you can use, and it should self-explanatory:
+ `set={levelSet}` - the `{levelSet}` will be replaced according to the name of the Tower's levelSet of you playing.
+ `level={LevelName}` - the `{levelName}` will be replaced according to the name of the Tower you're playing. If it's modded, it will be the LevelID of the level. If it's vanilla, it will be the ThemeName of the level.
+ `vanilla`.
+ `modded`.
+ `quest`.
+ `darkworld`.
+ `trials`.
+ `versus`.

To see the tags, you can use Debug Mode which you can pass to the launch arguments to the game or modify the launch.txt: `--debug` and type `logtags` in the developer console if it's enabled.

**Note that, the tag logic is `OR` and not `AND`. Looking for feedback around this.**

## Tags Usage
```xml
<TextureAtlas>
  <SubTexture name="aimers/blue" x="0" y="0" width="30" height="10" tag="level=Sacred Ground"/>
</TextureAtlas>
```

If you want two or more textures at the same time with different tags, but it conflict to the other texture file. There is a attribute called `mapTo` which map to the texture like how you do in name, except it has a different name to prevent name conflicts. A good example usage for this is in [Miasma Colors](https://gamebanana.com/mods/466427).

```xml
<TextureAtlas>
  <SubTexture name="aimers/blue" x="0" y="0" width="30" height="10" tag="level=Sacred Ground"/>
  <SubTexture name="aimers/blueRed" mapTo="aimers/blue" x="40" y="20" width="30" height="10" tag="level=Darkfang"/>
</TextureAtlas>
```

# Archer Loader
If you want to add or manage an archer easily, check out this amazing mod created by RedDude called [Archer Loader](https://github.com/RedDude/ArcherLoader) which basically improves the way how you create and load archers.

A documentation for Archer Loader can be found in the [Archer Loader Github](https://github.com/RedDude/ArcherLoader/wiki).
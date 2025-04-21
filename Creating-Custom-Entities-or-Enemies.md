This sections tells you how you can add your own enemy or entity in your mod. This requires a simple or advanced knowledge on coding with C# because it requires logic and process to have it works.

## Custom Enemies
To create a custom enemies, create a class that extends `TowerFall.Enemy`, add `using FortRise;` on the top of the file, and mark your class with `[CustomEnemy]` so that the game can detect it when it loads your level.

```csharp
using FortRise;


public class SlimeTurret : Enemy 
{
     public SlimeTurret(Vector2 position, Facing facing) : base(position, facing) {} 
}
```
This alone is enough to be registered in the registry, so what you have to do is to go to your FortModule in the Initialize method, and write the following code:
```csharp
public override void Initialize()
{
       Registry.Enemies.RegisterEnemies("SlimeTurret", new() 
       {
            Name = "Slime Turret",
            Loader = (position, facing, nodes) => new SlimeTurret(position, facing);
       });
}
```
You specify the id of your enemy, then in the second argument, you add a configuration for the enemy. Set its name as a visual hint for debug window, and a loader on how the enemy will spawn.

You can add more variant to the enemy when you have lots of feature.

You can also make a different set of enemy type with it by simply adding a static method for your entity.
```diff
public class SlimeTurret : Enemy 
{ 
+    public bool Shield;
+    public float Speed = 0.5f;
     public SlimeTurret(Vector2 position, Facing facing) : base(position, facing) {} 
}
```

```diff
public override void Initialize()
{
       Registry.Enemies.RegisterEnemies("SlimeTurret", new() 
       {
            Name = "Slime Turret",
            Loader = (position, facing, nodes) => new SlimeTurret(position, facing);
       });
+      Registry.Enemies.RegisterEnemies("SlimeTurretS", new() 
+      {
+           Name = "Slime Turret Shield",
+           Loader = (position, facing, nodes) => new SlimeTurret(position, facing) { Shield = true };
+      });
+      Registry.Enemies.RegisterEnemies("SlimeTurretEnraged", new() 
+      {
+           Name = "Slime Turret Enraged",
+           Loader = (position, facing, nodes) => new SlimeTurret(position, facing) { Speed = 3 };
+      });
}
```

Take note that, this guide does not create a fully blown entity, it is just a skeletal framework for you to work on.

## Custom Entity
### TODO
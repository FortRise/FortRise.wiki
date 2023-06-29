This sections tells you how you can add your own enemy or entity in your mod. This requires a simple or advanced knowledge on coding with C# because it requires logic and process to have it works.

## Custom Enemies
To create a custom enemies, create a class that extends `TowerFall.Enemy`, add `using FortRise;` on the top of the file, and mark your class with `[CustomEnemy]` so that the game can detect it when it loads your level.

```csharp
using FortRise;

[CustomEnemy("SlimeMod/SlimeTurret")]
public class SlimeTurret : Enemy 
{
     public SlimeTurret(Vector2 position, Facing facing) : base(position, facing) {} 
}
```
You have to define the constructor for it to be able to build your mod. There is only one allowed signature you can use for constructor, which is `SlimeTurret(Vector2 position, Facing facing)`. Exceeding to that will not work at all, or will be invalidated as the game doesn't know what you're trying to do.

You can also make a different set of enemy type with it by simply adding a static method for your entity.
```csharp
[CustomEnemy(
     "SlimeMod/SlimeTurret = Normal",
     "SlimeMod/SlimeTurretS = Shielded",
     "SlimeMod/SlimeTurretEnraged = Enraged"
)]
public class SlimeTurret : Enemy 
{ 
     private bool shield;
     private float speed = 0.5f;
     public static SlimeTurret Normal(Vector2 position, Facing facing) 
     {
          return new SlimeTurret(position, facing);
     }

     public static SlimeTurret Shielded(Vector2 position, Facing facing) 
     {
          var slimeTurret = new SlimeTurret(position, facing);
          slimeTurret.shield = true;
          return slimeTurret;
     }

     public static SlimeTurret Enraged(Vector2 position, Facing facing) 
     {
          var slimeTurret = new SlimeTurret(position, facing);
          slimeTurret.speed = 3f;
          return slimeTurret;
     }
     ...
}
```
The static method will then overshadowed the constructor and any signature is allowed as long as you assign it in the static method.

## Custom Entity
### TODO
This sections would help you to create a custom gamemode in versus mode.

# Creating the mode context.
This gamemode context is important if you want to have a session-based gameplay in your mode without having to messed around with `Session` class. 
```csharp
public class Awesomeness : IVersusGameMode 
{
     public string Name => "Baron";
     public Color NameColor => Color.LightPink;
     public Subtexture Icon => TFGame.Atlas["MyMod/gameModes/awesomeness"];

     public RoundLogic OnCreateRoundLogic(Session session) 
     {
         // TODO Create my own round logic.
     }
}
```
In this example, we created a class called Awesomeness which is derived from CustomGameMode. This is automatically been lookup by mod loader, as long as it initialized correctly and has their own round logic defined.

# Creating a Round Logic
Gamemode needs a round logic to be able to be played. In which case, we define our own round logic.
```csharp
public class AwesomenessRoundLogic : RoundLogic // You can freely inherit the vanilla round logic as well, as long as it's valid versus mode.
{
      public AwesomenessRoundLogic(Session session) : base(session, true) // false if you don't want a time limit on your game mode
      {

      }
}
```
And then, we instantiate this round logic in the gamemode context like this:
```diff
public class Awesomeness : IVersusGameMode 
{
     public string Name => "Baron";
     public Color NameColor => Color.LightPink;
     public Subtexture Icon => TFGame.Atlas["MyMod/gameModes/awesomeness"];

     public RoundLogic OnCreateRoundLogic(Session session) 
     {
+           return new AwesomenessRoundLogic(session);
     }
}
```

After that, in your FortModule in the Initialize method, use this following method:
```csharp
public override void Initialize() 
{
       Registry.GameModes.RegisterVersusGameMode(new Awesomeness());
}
```

This should work perfectly, however since this round logic does not have an actual logic, this won't really do anything and you are the one who can actually decide its function.

You can also pass the context in your round logic, just add a parameter that accepts your gamemode in your round logic, this is what the context is meant to be:
```csharp
public override RoundLogic CreateRoundLogic(Session session) 
{
    return new AwesomenessRoundLogic(session, this);
}
```

# Changing your coin sprite
Changing coin sprite is fairly easy, you just need to provide the sprite of your own, or just use the vanilla one like the skull. Inside on your game mode, add a function called OverrideCoinSprite() that accepts a `Sprite<int>` type. This is covered by the `IVersusGameMode` interface.

```diff
public class Awesomeness : IVersusGameMode 
{
     public string Name => "Baron";
     public Color NameColor => Color.LightPink;
     public Subtexture Icon => TFGame.Atlas["MyMod/gameModes/awesomeness"];

     public RoundLogic OnCreateRoundLogic(Session session) 
     {
            return new AwesomenessRoundLogic(session);
     }
+   public Sprite<int> OverrideCoinSprite(Session session)
+   {
+          return DeathSkull.GetSprite();
+   }

+   public int OverrideCoinOffset(Session? session)
+   {
+       return 12;
+   }
}
```

# Advanced
After registring a custom versus gamemode, it returns a `IVersusGameModeEntry` that you can use to check certain thing such as checking if a current gamemode is this gamemode:

```csharp
Session.MatchSettings.Mode == MyModule.AwesomenessGameMode.Modes;
```
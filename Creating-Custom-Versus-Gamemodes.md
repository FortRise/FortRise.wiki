This sections would help you to create a custom gamemode in versus mode.

# Creating the mode context.
This gamemode context is important if you want to have a session-based gameplay in your mode without having to messed around with `Session` class. 
```csharp
public class Awesomeness : CustomGameMode 
{
     public override void Initialize() 
     {
          // Load your mod's metadata here. Changing Name property is optional, however if you don't trust the loader, you can freely set it on your own.
          // Name = "AwesomeNess";
          // The Icon must point to your icon path. (MyMod is just an example, use your mod name instead).
          Icon = TFGame.Atlas["MyMod/gameModes/awesomeness"];
          NameColor = Color.Yellow; // NameColor is the text color that shown when the game started.
          TeamMode = false; // If it's team mode
     }

     public override void InitializeSounds() 
     {
          // Due to how FortRise loads vanilla sound, this is separated unless if you have your own custom sfx in your module.
          // EarnedCoinSound = ???;
          // LoseCoinSound = ???;
     }

     public override RoundLogic CreateRoundLogic(Session session) 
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
```csharp
public override RoundLogic CreateRoundLogic(Session session) 
{
    return new AwesomenessRoundLogic(session);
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
Changing coin sprite is fairly easy, you just need to provide the sprite of your own, or just use the vanilla one like the skull. Inside on your gamemode context, override a function called CoinSprite() that accepts a `Sprite<int>` type.

```csharp
public override Sprite<int> CoinSprite() 
{
     // For this example, we used the DeathSkull sprite.
     return DeathSkull.GetSprite();
}
```
If you need to adjust its offset on scoring, you can do it in `Initalize()`.
```csharp
public override void Initialize() 
{
     //... Snip ...
     CoinOffset = 12;
}
```

# Advanced
Custom gamemodes are registered in `ModRegisters`, in which case, you can use the game mode context to check the current mode.

```csharp
Session.MatchSettings.Mode == ModRegisters.GameModeType<MyGameMode>();
```
In this page, we will let you know that you can build your own screen shader in TowerFall.

# Prerequisites
+ FortRise v4.7.0 and above.
+ FXC Compiler Tool from the [June 2010 DirectX SDK](https://www.microsoft.com/en-us/download/details.aspx?id=6812)

# Setup
Create your FX file anywhere, Effects folder is recommended.
```
Mod
L meta.json
  Content
  L Effects
    L myshader.fx
```

# Shader Structure
Shaders do have an own structure depending on how the mod loader structure it as well. The current shader implementation is still lacking most of the features and we are looking for feedback.

Define the default parameters from the mod loader:
```hlsl
float4 uColor;
float uDeltaTime;

sampler2D uTexture0 : register(s0);
sampler2D uTexture1 : register(s1);
sampler2D uTexture2 : register(s2);

float2 uTextureSize0;
float2 uTextureSize1;
float2 uTextureSize2;
```

## Parameters defined
`uColor` is a defined color that is passed by the user.
`uDeltaTime` is a delta time that is automatically passed by the engine.

`uTexture0` is a defined texture that is sent by the user before applying the shader.
`uTexture1` is a defined texture that is sent by the user before applying the shader, but this texture slot is also touching by the game's lightning engine, so you better be careful using this specific slot.
`uTexture2` is a defined texture that is sent by the user before applying the shader.

`uTextureSize[n]` is a width and height of these textures from the texture slots.

# Creating the shader

Below these parameters, is the logic of your shader. For now, we define our own VertexOutput for structing our input paremeters in the PixelShader. And then we created a PixelShader beneath it and then we return the output color.
```hlsl
struct VertexOutput {
    float4 Position: SV_POSITION;
    float2 TexCoord: TEXCOORD0;
    float4 Color: COLOR0;
};

float4 DarkPS(in VertexOutput input): COLOR0 {
     float2 pos = input.TexCoord.xy;
     float4 color = tex2D(uTexture1, pos) * input.Color; // Use the correct texture slot that you've passed.

     color.rgb = color.r * 0 + color.g * 0 + color.b * 0;
     return color;
}
```

After creating your pixel shader, it's time to define our own technique to be able to compile our PixelShader.

```hlsl
technique Tech1 {
    // The name of your pass differs
    pass BlackShader {
         PixelShader = compile ps_2_0 DarkPS();
    }
}
```

Then compile your shader and output it as a .fxb file.
```bash
fxc /T fx_2_0 /Fo <output.fxb> <input.fx>
```

# Loading your shader
To load your shader in your mods, use `Content.LoadShader` in your `LoadContent`.

```csharp
public static MiscShaderResource DarkShader;
public override void LoadContent() 
{
     // The second parameters should be the name of your shader pass.
     DarkShader = Content.LoadShader<MiscShaderResource>("Effects/myshader.fxb", "BlackShader", out var _);
}
```

# Creating the filter
Shader is just a resource you can use to apply in the draw calls, but we haven't created a filter yet. This is great because you can use your shader anywhere else, but FortRise makes it easier to apply it to levels using the ShaderFilter API. To do this, create a class that derived from `ShaderFilter` and override the needed methods.

```csharp
public class DarkFilter : ShaderFilter 
{
    public override void AfterRender(RenderTarget2D canvas)
    {
    }

    public override void BeforeRender(RenderTarget2D canvas)
    {

    }

    public override void Render(RenderTarget2D canvas)
    {
         // Todo: Apply the shader here
    }


     public override void Activated(LevelRenderData data) 
     {
           base.Activated(data);
     }

     public override void Deactivated() 
     {
           base.Deactivated(data);
     }
}
```

# Applying the shader
To apply the shader in the filter, take your shader from your module, and use it inside of the shader region. Then pass the level buffer in any of the texture slot, in which case, you can use any slot you want, as long as you are careful. For now, we use the slot 1.
```csharp
public override void Render(RenderTarget2D canvas) 
{
      var shader = MyModule.DarkShader;
      Draw.SpriteBatch.BeginShaderRegion();

      shader.UseTexture1(ForegroundRenderTarget); //ForegroundRenderTarget is a field in ShaderFilter.
      shader.Apply(); // Apply the shader.
      Draw.SpriteBatch.Draw(ForegroundRenderTarget, Vector2.Zero, Color.White); // Then draw the level buffer.
      Draw.SpriteBatch.EndShaderRegion();
}
```

# Activate the shader
This shader is fully completed, now we need to activate it in our level. To do this, we can hook the Level Begin's method to get around with it.

```csharp
public override void Load() 
{
      On.TowerFall.Level.Begin += Begin_patch;
}

public override void Unload() 
{
      On.TowerFall.Level.Begin -= Begin_patch;
}

private void Begin_patch(On.TowerFall.Level.orig_Begin orig, TowerFall.Level self) 
{
     orig(self); // Must call!
     var darkFilter = new DarkFilter();
     self.Activate(darkFilter);
}
```

Then this shader is activated once the level is created.
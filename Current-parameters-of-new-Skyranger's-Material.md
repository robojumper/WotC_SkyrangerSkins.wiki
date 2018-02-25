## Info
There are three main parts that can be customized with SkyrangerCustomizable_TC material:
* Tint color of whole Skyranger (separately with it's color accents)
* Pattern which inherits the color of tint
* Decal and it's color

## Possible params
**Primary Color** - color of almost entire Skyranger (as well as the pattern)  
**Secondary Color** - color of the accents on the Skyranger (the nose and rest yellow parts)  
**Decal Color** - color of the decal

**Decal** - points to the texture of decal  
**DecalTintable** - Tells material if texture is tintable or not, some might be multicolored and we don't want them to tint (bool)  
**DecalUse** - Enables the entire decal system (bool)  
**DecalForceAlpha** - if decal has very detailed alpha, it will look bad when put on pattern. This forces alpha recalculated from texture itself, rather than using the channel, it's not ideal, but hey

**Pattern** - points to pattern texture  
**Pattern_UVScale** - scale of the pattern (default 3.0)  
**PatternUse** - Enables usage of pattern

**Use Secondary Tint** - Enables recoloring via Secondary Color  
**Use Tint** - Enables tinting the Skyranger


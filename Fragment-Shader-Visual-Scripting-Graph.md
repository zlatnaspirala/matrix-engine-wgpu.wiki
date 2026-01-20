## FluxCodexShader Graph editor API



INPUT / ENGINE DATA
<pre>
Node | Output
-- | --
UV | vec2f
FragPos | vec3f
Normal | vec3f
ViewDir | vec3f
Time | f32
CameraPos | vec3f
GlobalAmbient | vec3f
Selected | f32
</pre>


CONSTANTS
<pre>
Node | Output
-- | --
Float | f32
Vec2 | vec2f
Vec3 | vec3f
Vec4 | vec4f
Color | vec3f / vec4f
</pre>

<pre>
### MATH (SCALAR)

Add
Subtract
Multiply
Divide
Pow
Sqrt
Abs
Min
Max
Clamp
Saturate
Lerp (mix)
Smoothstep
Step
Fract
Floor
Ceil
Mod
Sin / Cos / Tan

### VECTOR OPS

Dot
Cross
Normalize
Length
Reflect
Refract
FaceForward
Distance

### COLOR OPS

RGB ↔ HSV
Grayscale
Contrast
Brightness
Gamma
Invert
Desaturate
MultiplyColor
AddColor
Overlay
Fresnel

### TEXTURES

TextureSample2D
TextureArraySample
NormalMap
MetallicRoughness
ShadowMapCompare
UV Transform

### PBR CORE

GetPBRMaterial
FresnelSchlick
DistributionGGX
GeometrySchlickGGX
GeometrySmith
CookTorranceBRDF

### LIGHTING

DirectionalLight
PointLight
SpotLight
SpotAttenuation
LightLoop
ShadowVisibility

### FLOW / LOGIC

If
Compare
Select
ForLoop (controlled)
Break
Switch (future)

### STRUCT / ADVANCED

StructBreak
StructMake
InlineFunction
InlineWGSL
CustomBinding
</pre>



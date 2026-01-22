
<pre>

1️⃣ Animated UV Scrolling (Moving Texture)
Time → Multiply (speed) → Add (to UV.x or UV.y) → TextureSampler
Example flow:
Time ──→ Multiply ──→ CombineVec4 ──→ TextureSampler ──→ FragmentOutput
           ↑              ↑
        Float(0.5)      UV.x, (Time*0.5), 0, 0
This makes your texture scroll horizontally!

2️⃣ Pulsating Color (Breathing Effect)
Time → Sin → Multiply → Color
Example:
Time ──→ Sin ──→ Multiply ──→ Add ──→ MultiplyColor ──→ FragmentOutput
                    ↑          ↑            ↑
                Float(0.5)  Float(0.5)  TextureSample
This creates a pulsing brightness (0.5 + 0.5*sin(time))

3️⃣ Animated Contrast (Flickering)
Time → Sin → Add → Contrast
Time ──→ Sin ──→ Add ──→ Contrast.contrast
                  ↑           ↑
              Float(1.5)   TextureSample.color
Makes your texture contrast pulse!

4️⃣ Color Shifting (Rainbow Effect)
Time → Sin/Cos → CombineVec4 → MultiplyColor
Time ──┬→ Sin ──→ CombineVec4 ──→ FragmentOutput
       │           ↑ (R)
       ├→ Cos ────→ (G)
       │           ↑
       └→ Sin*0.5 → (B), Float(1.0) → (A)
Creates a color-cycling effect!

5️⃣ Wave Distortion (Wavy Texture)
UV → Add (Sin(Time) offset) → TextureSampler
UV.y ──→ Add ────→ CombineVec4 ──→ TextureSampler
          ↑            ↑
Time → Sin → Multiply  UV.x, (UV.y + wave), 0, 0
             Float(0.1)
Creates vertical waves in your texture!

6️⃣ Glowing Effect (Emissive Pulse)
Time → Sin → OneMinus → Power → EmissiveOutput
Time → Sin → OneMinus → Power → Multiply → EmissiveOutput
                         ↑        ↑
                    Float(3.0)  Color(red)
Creates a pulsing glow that gets brighter/dimmer!

</pre>
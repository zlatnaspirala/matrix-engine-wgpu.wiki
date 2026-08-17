# GPU Features

Important: don't compress PNG/JPG yourself at runtime.
Don't do:
PNG ↓ JS ↓ BC compression ↓ GPU
That's expensive and defeats the purpose.


## 1. Offline: bake BC-compressed files (once, at build time)
Suggest to install `ImageMagick.Q16`.

<pre>
winget install ImageMagick.Q16

  "webp-to-dds": "npm run webp-to-dds0 && npm run webp-to-dds1",
  "webp-to-dds0": "cd public/res/textures/ && for %f in (*.webp) do magick \"%f\" \"%~nf.dds\"",
  "webp-to-dds1": "cd public/res/textures/env-maps/ && for %f in (*.webp) do magick \"%f\" \"%~nf.dds\""
</pre>


## BC-compressed texture can use:
<pre>
bc1-rgba-unorm — RGB + alpha, low memory
bc3-rgba-unorm — better alpha
bc4-r-unorm — one-channel
bc5-rg-unorm — two-channel, very useful for normal maps
bc6h-rgb-float — HDR
bc7-rgba-unorm — high-quality RGBA
</pre>


## ❌ What you CANNOT change at runtime

These are pipeline-baked:
primitive.topology
primitive.cullMode
primitive.frontFace
depthStencil
blend
vertex buffers layout
shader modules


## For topology :
✅ What MUST be recreated when topology changes
Required:
✅ RenderPipeline
❌ Buffers → NOT required
❌ Bind groups → NOT required
❌ Uniform buffers → NOT required

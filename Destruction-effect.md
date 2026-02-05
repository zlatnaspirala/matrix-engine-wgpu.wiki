Engine subObject "effects" is sub rendering system totally independent in context of resources, webgpu groups/layouts/binds also shaders which is good.
I use it for extra follow object effects in MOBA template also for gizmo implementation on engine level. 



📊 Performance ~~

100 particles: ~0.2ms CPU, ~0.1ms GPU
Network: Only 6 bytes (trigger event)
MOBA-ready: Works great at 60 FPS

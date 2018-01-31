The engine uses a fixed function pipeline in the engine code. While this can be programmatically modified, the different stages are relative interlaced code wise and may take some work. The engine is utilizes mostly deferred rendering, but does forward rendering for transparencies, reflections and overlays.

1. We render off-screen buffers like those for reflection and shadow maps.
1. We render the geometry to the frame buffer and an additional render target.
1. We render the same geometry using forward lighting using potentially custom shaders.
1. We render shadow contributions from multiple stages (deferred shadowing).
1. We render translucent objects in a back to front order.
1. We render overlays to off screen buffers.
1. We composite UI and overlays onto the final scene.
1. Present.
Part of the [[Game Loop]]

- Shaders - hold the shader bytecode as well as the bindings which are present in the shader.
- EffectInstances - combine a vertex declaration as well as pipeline state and actual cbuffers to hold the data.


The engine uses a fixed function pipeline in the engine code. While this can be programmatically modified, the different stages are relative interlaced code wise and may take some work. The engine is utilizes mostly deferred rendering, but does forward rendering for transparencies, reflections and overlays.

1. We render off-screen buffers like those for reflection and shadow maps.
1. We render the geometry to the frame buffer and an additional render target.
1. We render the same geometry using forward lighting using potentially custom shaders.
1. We render shadow contributions from multiple stages (deferred shadowing).
1. We render translucent objects in a back to front order.
1. Apply screen space effects.
1. We render overlays to off screen buffers.
1. We composite UI and overlays onto the final scene.
1. Present.

In CryEngine, there are 9 GBuffers as seen [here](http://docs.cryengine.com/display/SDKDOC2/Physically+Based+Shading+-+Debugging). Shaders are used to render to the GBuffers from a specific format (parallax, etc). And then shaders are used to do forward rendering of translucent effects. Potentially different shaders can be utilized to render different types of light sources, but they're relatively similar.

Rendering planets may require special shaders and we would have to figure out how we would want to approach that.

## References
https://docs.aws.amazon.com/lumberyard/latest/userguide/graphics-concepts.html
http://docs.cryengine.com/display/SDKDOC2/Physically+Based+Shading+-+Debugging
https://www.resetera.com/threads/zelda-breath-of-the-wild-the-technical-analysis.8197/
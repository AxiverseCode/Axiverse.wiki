The graphics engine is currently built on top of DirectX 12 via [Sharp DX](https://github.com/sharpdx/SharpDX) with inspiration from [Xenko](https://git.xenko.com/xenko/Xenko-Runtime). Initially, we won't worry about supporting other APIs in our abstraction later.

## Rendering

**[[Rendering Pipeline]]**
1. Update & query spatial index
1. Visibility culling with frustum
1. Extract renderables from visible set
1. Pass that set to different pipelines
    1. If the pipeline is interested in the renderable, they can cache it.
1. Iterate through the pipelines
    1. Generate any frame data (such as animation transforms)
    1. Fill constant buffers, utilizing buffers from the pool
    1. Generate command lists
1. Sequential execution of command lists on primary thread
1. Release unused buffers to pool and perform clean up

## Renderer (Graphics Device)
The renderer is the primary interface with hardware. It handles the setup of the graphics device and the render targets. All resources created are linked to the renderer. In addition the renderer manages changes in system state such as recreating resources or resizing the render targets.

## Pipelines
For each frame, we execute a similar set of commands to render the frame. We abstract each set of similar commands into a pipeline which can take a set of resource, entities, or other collection of objects and set up the necessary state and issue the commands necessary to draw them. Between the pipelines, we pass the primary render target to be rendered to as well as optional other resources or render targets for more complex operations such as deferred rendering.

**Pipelines**
- [[Resource Pipeline]]
  - Reloads any resources which will be used but has been purged from the cache as a last resort operation.
  - Uploads textures, geometry, and other data from upload buffers to GPU buffers.
  - Creates mip-maps for textures which have been loaded using compute shaders.
- [[Shadow Pipeline]]
  - Iterates through all relevant shadow casters.
  - Renders a depth map of all simplified shadow geometry in the view of the shadow caster.
  - Changes the depth map into a usable resource and binds it to the shadow caster.
- [[Forward Pipeline]]
  - Iterates through all visible entities.
  - Extracts renderable data from those entities.
  - Groups renderables by mesh.
  - Sets the shader state and renders opaque geometry front to back (preferably).
  - Sets the shader state and renders transparent geometry back to front.
- [[Interface Pipeline]]
  - Iterates through each control and request a draw be done.
  - Some controls may draw to a buffer and only update dirty areas.
  - Then render the buffer if needed.

### Collection
During the initial phase of the pipelines, we allow them to collect the data which they need. For rendering pipelines, this generally means getting all the entities which are visible to be drawn and extracting any necessary material and geometry data. In addition, if frame specific data needs to be computed such as transformation matrices for animation keyframes, they can be done in this stage as well. All the collection is done before any of the passes are executed.

### Passes
The actually render calls are rendered in passes. Here, pipelines are executed in order with passes run sequentially within each pipeline. The pass takes the data collected and generates the commands and data which will be passed to the device. More complex pipelines may have several different passes which perform separate steps to render the pipeline. The most obvious use of this is for deferred rendering which first renders geometry data and material into several different buffers and then composites them and applies lighting, SSAO, and other effects to the scene, minimizing overdraw for complex shaders.

## Geometry Pipelines
This is a more detailed documentation about geometry pipelines such as the forward pipeline and the deferred pipeline.

In the collection phase, we make heavy use of the spatial index of the scene. In particularly we want to extract all models within the view frustum and any lights which can affect models within the view frustum. For space simulation, we have the added complexity in that there is potentially infinite view range which means that large objects in the distance should be rendered. Objects are culled by their view significance as well.

Forward Rendering Passes:

- Shadow Map Generation
- Cube Map Generation
- Opaque Geometry
- Transparent Geometry
- Screen Space Effects

Deferred Rendering Buffers:

- Color / Emissive
- Normal / Depth

Deferred Passes:

- Opaque Geometry
- Shadow Map Generation
- Cube Map Generation
- Compositing
- Transparent Geometry
- Screen Space Effects

## Further Reading
- [Physically-based rendering, and you can too.](https://www.marmoset.co/posts/physically-based-rendering-and-you-can-too/)
- [View frustum culling](http://www.lighthouse3d.com/tutorials/view-frustum-culling/)
- [Starcraft II: effects & techniques](https://developer.amd.com/wordpress/media/2013/01/Chapter05-Filion-StarCraftII.pdf)
- [PBR deferred rendering](http://www.hiagodesena.com/pbr-deferred-renderer.html)
- [Visual Effects in Star Citizen](https://twvideo01.ubm-us.net/o1/vault/gdc2015/presentations/Brown_Alistair_VisualEffectsIn.pdf)
- [Star Citizen | Render to Texture & Secondary Viewports](https://robertsspaceindustries.com/community/citizen-spotlight/8808-Star-Citizen-Render-To-Texture-amp-Secondary-Viewports)
- [Secrets of CryENGINE 3 Graphics Technology](http://www.klayge.org/material/4_1/SSR/S2011_SecretsCryENGINE3Tech_0.pdf)
- [Community post of Star Citizen graphics tech](https://www.reddit.com/r/starcitizen/comments/3ogi3o/im_an_tech_artist_in_the_industry_and_id_love_to/)
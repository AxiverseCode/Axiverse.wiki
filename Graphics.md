The graphics engine is currently built on top of DirectX 12 via [Sharp DX](https://github.com/sharpdx/SharpDX) with inspiration from [Xenko](https://git.xenko.com/xenko/Xenko-Runtime). Initially, we won't worry about abstraction of the rendering engine, although this is a possibility later on to be 

## Renderer
The renderer is the primary interface with hardware. It handles the setup of the graphics device and the render targets. All resources created are linked to the renderer. In addition the renderer manages changes in system state such as recreating resources or resizing the render targets.

## Pipelines
For each frame, we execute a similar set of commands to render the frame. We abstract each set of similar commands into a pipeline which can take a set of resource, entities, or other collection of objects and set up the necessary state and issue the commands necessary to draw them. Between the pipelines, we pass the primary render target to be rendered to as well as optional other resources or render targets for more complex operations such as deferred rendering.

- [[Resource Pipeline]]
- [[Forward Pipeline]]
- [[Interface Pipeline]]

### Collection
During the initial phase of the pipelines, we allow them to collect the data which they need. For rendering pipelines, this generally means getting all the entities which are visible to be drawn and extracting any necessary material and geometry data. In addition, if frame specific data needs to be computed such as transformation matrices for animation keyframes, they can be done in this stage as well. All the collection is done before any of the passes are executed.

### Passes
The actually render calls are rendered in passes. Here, pipelines are executed in order with passes run sequentially within each pipeline. The pass takes the data collected and generates the commands and data which will be passed to the device. More complex pipelines may have several different passes which perform separate steps to render the pipeline. The most obvious use of this is for deferred rendering which first renders geometry data and material into several different buffers and then composites them and applies lighting, SSAO, and other effects to the scene, minimizing overdraw for complex shaders.
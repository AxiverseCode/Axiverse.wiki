The game loop is designed as follows:

- `Game:Advance`
    - `GameSystem[i]:Update` - Updates each game system.
        - `SceneSystem:Update` - The scene system updates.
            - `SceneProcessor[i]:Process` - Each processor (system in entity-component-system) does its work.
        - `CompositingSystem:Update` - The compositing system updates.
            - `CompositingStage[i]:Collect` - Filters the entities from the scene system which is relevant to this stage.
            - `CompositingStage[i]:Extract` - Extracts information from the collected entity/components.
    - `GameSystem[i]:Render` - Render each game system, next update can start in parallel.
        - `CompositingSystem:Render` - The compositing system updates
            - `CompositingStage[i]:Render` - Each stage of compositing executes sequentially.
                - `CompositingFeature[i]:Prepare` - Prepares temporary data such as constant buffers.
                    - `CompositingPipeline[i]:Process`
                - `CompositingFeature[i]:Render` - Sets up shaders and state for the feature
                    - `CompositingRenderer[i]:Render` - Dispatches draw calls for the specified type of renderable.
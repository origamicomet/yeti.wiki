## Using Deferred Rendering

To use deferred rendering, use the appropriate _render_config_ by setting `application.graphics.config` in the application's _manfiest_ to `engine/rendering/deferred`.  Also include the `engine/rendering/deferred` package in `application.boot.packages` list, and set `resources.compiler.environment.renderer` in the project's _project_ to `deferred`.

## Implementation

### Geometry Buffer

| Render Target   | Red              | Green           | Blue            | Alpha           |
|:---------------:|:----------------:|:---------------:|:---------------:|:---------------:|
| Depth & Stencil | Depth            |        -        |        -        | Stencil         |
| Render Target 0 | Diffuse (RGB)    |        -        |        -        | _Unused_        |
| Render Target 1 | Normal (Encoded) |        -        | Roughness       | Metalicness     |
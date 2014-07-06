## Using Deferred Rendering

To use deferred rendering, use the appropriate _render_config_ by setting `application.graphics.config` in the application's _manfiest_ to `engine/rendering/deferred`.  Also include the `engine/rendering/deferred` package in `application.boot.packages` list, and set `resources.compiler.environment.renderer` in the project's _project_ to `deferred`.

## Implementation

Butane's deferred rendering implementation uses _deferred shading_ rather than _deferred lighting_ for various reasons, notably:

  1. to reduce the number of scene passes and associated costs;
  2. to reduce the cost of intermediary buffers; and
  3. to allow for implementation of lighting and shading in general computation shaders.

### Geometry Buffer

| Render Target   | Red              | Green           | Blue            | Alpha           |
|:---------------:|:----------------:|:---------------:|:---------------:|:---------------:|
| Depth & Stencil | Depth            |        -        |        -        | Stencil         |
| Render Target 0 | Diffuse (RGB)    |        -        |        -        | _Unused_        |
| Render Target 1 | Normal (Encoded) |        -        | Roughness       | Metalicness     |

or

| Render Target   | Red              | Green           | Blue             | Alpha           |
|:---------------:|:----------------:|:---------------:|:----------------:|:---------------:|
| Depth & Stencil | Depth            |        -        |        -         | Stencil         |
| Render Target 0 | Diffuse (YCoCg)  |        -        | Specular (YCoCg) |        -        |
| Render Target 1 | Normal (Encoded) |        -        | Roughness        | _Unused_        |
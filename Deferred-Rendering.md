(TODO: Describe deferred rendering and its advantages and disadvantages.)

## Using Deferred Rendering

To use deferred rendering, use the appropriate _render_config_ by setting `application.graphics.config` in the application's _manifest_ to `core/rendering/deferred`.  Also include the `core/rendering/deferred` package in `application.boot.packages` list, and set `compiler.environment.renderer` in the project's `.project` to `deferred`.

## Implementation

Yeti's deferred rendering implementation uses _deferred shading_ rather than _deferred lighting_ for various reasons, notably:

  1. to reduce the number of scene passes and associated costs;
  2. to reduce the cost of intermediary buffers; and
  3. to allow for implementation of lighting and shading in general computation shaders.

### Geometry-buffer

The geometry-buffer is highly compressed as a memory and bandwidth optimization:

  * Material diffuse and specular are YCoCg encoded and sub-sampled a la ["The Compact YCoCg Frame Buffer", Mavridis and Papaioannou 2012], with heavily optimized reconstruction by leveraging _fetch4_ and _gather4_.
  * Surface normals are encoded into two components via stereographic projection a la Crysis 3.
  * In the future, additional material parameters such as surface depth for SSS a la Frostbite 2, or material information a la Destiny, will be encoded in a global texture and looked up via ID. 


| Render Target   | Red              | Green           | Blue             | Alpha           |
|:---------------:|:----------------:|:---------------:|:----------------:|:---------------:|
| Depth & Stencil | Depth            |        -        |        -         | Stencil         |
| Render Target 0 | Diffuse (YCoCg)  |        -        | Specular (YCoCg) |        -        |
| Render Target 1 | Normal (Encoded) |        -        | Roughness        | ID _(Reserved)_ |
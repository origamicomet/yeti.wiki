(TODO: Describe forward rendering and its advantages and disadvantages.)

## Using Forward Rendering

To use forward rendering, use the appropriate _render_config_ by setting `application.graphics.config` in the application's _manifest_ to `engine/rendering/forward`.  Also include the `engine/rendering/forward` package in `application.boot.packages` list, and set `resources.compiler.environment.renderer` in the project's _project_ to `forward`.

## Implementation

(TODO: Describe Butane's forward rendering implementation and its advantages and disadvantages.)

### Spherical Harmonics

(TODO: Describe spherical harmonic lighting and its advantages and disadvantages.)

### Tiled-forward & Forward+

(TODO: Describe tiled-forward and forward+ rendering and its advantages and disadvantages.)

(Tiled-forward rendering can likely be implemented in OpenGL 2.1!)
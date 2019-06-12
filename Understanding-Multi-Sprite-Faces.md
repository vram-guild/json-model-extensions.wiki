# What
JMX allows you to define faces with two sprites.  The two sprites share the same geometry, colorIndex, and tag value, but uv coordinates, color and lighting can be different.

This feature is ideal for borders and decals. Implementing something like a "glowing ore" block becomes very simple. Dual textures can make models that employ colorized greyscale textures appear less "flat" by adding a detail overlay with a contrasting color.  Creative model artists will find other uses beyond these.

# Example
![Multi-Sprite Example](https://github.com/grondag/json-model-extensions/blob/master/assets/redstone_glow.png)

# Why
These same effects can be achieved by specifying faces twice. So why have this feature at all?  There are several reasons:

1. Model specification is more concise - you only specify the geometry once.  The intention is more clear and it's less likely you'll make mistakes that involve mismatched geometry.

2. Renderers that support sprite depth can avoid duplicate face culling checks.  Both faces can be checked at the same time. (JMX quads are baked into Mesh objects, and cull face is a per-quad property in meshes.)

3. Quad Transformers - a feature that will be added to JMX - can operate on both quads at the same time and use sprite depth to distinguish one quad from another.  But this only works if the renderer supports quads with multiple sprite depth.

4. Renderer implementations can avoid the overhead of translucency blending and/or sorting with translucent overlays if the base layer is known to be a solid texture.  Currently, only Canvas does this.

# Limitations
The Fabric Renderer API allows for the existence of multi-sprite renderers by including a spriteIndex parameter on  methods related to sprites.  However, support for multiple sprites in Indigo is currently disabled.

FREX introduces full support for multiple sprite layers and Canvas currently supports a maximum sprite depth of three. 

Because of this inconsistency, JMX operates different depending on which renderer is active:

* **Indigo**: JMX emits two quads when multi-sprite faces are specified.  The two quads share the same tag, colorIndex and geometry but will have different render materials if material specifications are different. 

* **Canvas**: JMX emits a single quad with a material that includes information for both sprites.  

### Implications
Generally, this works fine.  However, Quad Transformers (not yet supported) running on Indigo will not be able to identify different sprite layers using the `spriteIndex` parameter.  (SpriteIndex will always be 0.)  Similarly, tag and colorIndex will always be the same.

This limitation is important for something like a connected textures quad transformer that needs to alter only one  sprite layer.

Currently there are two workarounds:

1. Avoid this feature and specify multiple faces.  Tag can then be used by quad transforms to reliably identify targets.  However, Canvas will not be able to optimize overlay rendering.  (See cautions, below.)

2. Use a material attribute that varies by layers as a signal to the quad transformer.  For example, `disableColorIndex` is often irrelevant and could serve this purpose.  The transformer can change the material value at time of transformation if needed.  This workaround will require special-case handling in the transformer implementation, typically relying on `Frex.isAvailable()`

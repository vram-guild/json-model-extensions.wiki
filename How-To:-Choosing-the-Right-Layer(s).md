Normally, the texture blending mode (solid, cutout, cutout-mipped or translucent) is determined for the entire model by the type of block. JMX, thanks to the [Fabric Rendering API](https://github.com/grondag/renderosity/wiki/Rendering-Mods-and-Libraries#fabric-rendering-api), allows every quad to be assigned a different "layer" that overrides the block-level mode.  

> **Developer Notes**:
> In the Fabric view of the Minecraft source code, what JMX calls "layer" is known as `BlockRenderLayer`. In the Rendering API it is set via [`MaterialFinder.blendMode()`](https://grondag.github.io/renderosity/fabric-api-javadoc/net/fabricmc/fabric/api/renderer/v1/material/MaterialFinder.html#blendMode-int-net.minecraft.block.BlockRenderLayer-).

JMX also enables faces with two sprites and each sprite can have a different layer.  This is often useful for overlay and partial emissive effects. More information on this feature is available [here](https://github.com/grondag/json-model-extensions/wiki/Understanding:-Multi-Sprite-Faces).

Minecraft offers four layers to choose from, described in the table below.

> **Alpha What?**: For a brief explanation of alpha channel, consult [this article (quora.com)](https://www.quora.com/What-exactly-is-an-alpha-channel-in-an-image).

Layer | Alpha Channel Meaning | Use For
--- | --- | ---
`solid` | Ignored | Blocks or quads that are fully opaque, with no holes or translucency. 
`cutout` | Sprite pixels with alpha < 0.5 are not rendered. ("cut out") | Description goes here
`cutout_mipped` | Sprite pixels with alpha < 0.5 are not rendered. ("cut out") | Description goes here
`translucent` | Sprite pixels are blended with background to appear translucent. Alpha = 0 is invisible, and alpha = 1 appears fully opaque solid, with values in between appearing more or less opaque. | Description goes here
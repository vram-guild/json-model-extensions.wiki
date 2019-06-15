# Welcome to the JMX wiki!

JSON Model Extensions adds support for Fabric Rendering API and FREX features to Minecraft JSON model loading. It can also be configured to load all JSON models as Fabric/FREX meshes, which may offer a modest reduction in memory usage due to more efficient data structures.

## Current Features

* Backwards compatibility with Vanilla model JSONs
* Alternate face definitions for Vanilla, Indigo and Canvas (or future FREX renderers)
* Up to two sprite layers per face
* Per-layer control of render layer, diffuse shading, ambient occlusion. color and color index application
* Per-quad tags
* Material inheritance, similar to other JSON model inheritance
* Support for separate definition for FREX renderers (useful for shaders)
* FREX definitions can reference shaders loaded via FREX JSON material loader

## Documentation

* [Intro: JMX for Mod Developers](https://github.com/grondag/json-model-extensions/wiki/Intro:-JMX-for-Mod-Developers)
* [Intro: JMX For Resource Packs](https://github.com/grondag/json-model-extensions/wiki/Intro:-JMX-For-Resource-Packs)
* [Tutorial: Glowing Ore (WIP)](https://github.com/grondag/json-model-extensions/wiki/Tutorial:-Glowing-Ore)
* [How To: Choosing the Right Layer(s)](https://github.com/grondag/json-model-extensions/wiki/How-To:-Choosing-the-Right-Layer(s))
* [How To: Preparing Double-Layer Cutout Textures](https://github.com/grondag/json-model-extensions/wiki/How-To:-Preparing-Double-Layer-Cutout-Textures)
* [Understanding: Multi-Sprite Faces](https://github.com/grondag/json-model-extensions/wiki/Understanding:-Multi-Sprite-Faces)
* [Reference: JMX Specification](https://github.com/grondag/json-model-extensions/wiki/Reference:-JMX-Specification)

See the [Renderosity Wiki](https://github.com/grondag/renderosity/wiki) for more information on rendering with the Fabric tool chain.

## Features in Development
* Model Transformers

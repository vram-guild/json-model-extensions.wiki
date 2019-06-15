# Welcome to the JMX wiki!

JSON Model Extensions adds support for Fabric Rendering API and FREX features to Minecraft JSON model loading. It can also be configured to load all JSON models as Fabric/FREX meshes, which may offer a modest reduction in memory usage due to more efficient data structures.

## Current Features

* Backwards compatibility with Vanilla model JSONs
* Alternate face definitions for Vanilla, Indigo and Canvas (or future FREX renderers)
* Up to two sprite layers per face
* Per-sprite control of render layer, diffuse shading, ambient occlusion. color and color index
* Per-quad tags
* Material inheritance similar to JSON model texture inheritance
* FREX definitions can reference shaders loaded via FREX JSON material loader

## Documentation

* [Intro: JMX for Mod Developers](https://github.com/grondag/json-model-extensions/wiki/Intro:-JMX-for-Mod-Developers)
* [Intro: JMX For Resource Packs](https://github.com/grondag/json-model-extensions/wiki/Intro:-JMX-For-Resource-Packs)
* [Example: Glowing Ore](https://github.com/grondag/json-model-extensions/wiki/Example:-Glowing-Ore)
* [Understanding: Multi-Sprite Faces](https://github.com/grondag/json-model-extensions/wiki/Understanding:-Multi-Sprite-Faces)
* [How To: Choosing the Right Layer(s)](https://github.com/grondag/json-model-extensions/wiki/How-To:-Choosing-the-Right-Layer(s))
* [How To: Preparing Double-Layer Cutout Textures](https://github.com/grondag/json-model-extensions/wiki/How-To:-Preparing-Double-Layer-Cutout-Textures)
* [Reference: JMX Specification](https://github.com/grondag/json-model-extensions/wiki/Reference:-JMX-Specification)

See the [Renderosity Wiki](https://github.com/grondag/renderosity/wiki) for more information on rendering with the Fabric tool chain.

## Notices

* JMX require Indigo 0.1.7 from Fabric API 0.3.0+build.185 or higher to work without shaders
* JMX requires Canvas 0.7.1 (alpha) or higher to work with shaders
* Required versions of FREX and Fermion libraries are included with JMX

## Features in Development
* Model Transformers
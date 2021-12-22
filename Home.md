# Welcome to the JMX wiki!

JSON Model Extensions adds support for Fabric Rendering API and FREX features to Minecraft model loading. It can also be configured to load all JSON models as Fabric/FREX meshes, which may offer a modest reduction in memory usage due to more efficient data structures.

> **Documentation is consistent with [JMX v0.2.3](https://github.com/grondag/json-model-extensions/releases/download/v0.2.3-beta/jmx-0.2.3+build.44.jar).  Earlier versions will not work correctly!**

## Current Features

* Backwards compatibility with Vanilla model JSONs
* Alternate face definitions for Vanilla, Indigo and Canvas (or future FREX renderers)
* Any number of sprite layers per face
* Per-sprite control of render layer, diffuse shading, ambient occlusion. color and color index
* Per-quad tags
* Material inheritance similar to JSON model texture inheritance
* FREX definitions can reference shaders loaded via FREX JSON material loader
* Ready-made extended versions of many Vanilla parent models
* Retextured Models - create retextured versions of existing JSON models without new JSON files.

## Documentation

* [Intro: JMX for Mod Developers](https://github.com/grondag/json-model-extensions/wiki/Intro:-JMX-for-Mod-Developers)
* [Intro: JMX For Resource Packs](https://github.com/grondag/json-model-extensions/wiki/Intro:-JMX-For-Resource-Packs)
* [Example: Glowing Ore](https://github.com/grondag/json-model-extensions/wiki/Example:-Glowing-Ore)
* [Understanding: Multi-Sprite Faces](https://github.com/grondag/json-model-extensions/wiki/Understanding:-Multi-Sprite-Faces)
* [How To: Choosing the Right Layer(s)](https://github.com/grondag/json-model-extensions/wiki/How-To:-Choosing-the-Right-Layer(s))
* [How To: Preparing Double-Layer Cutout Textures](https://github.com/grondag/json-model-extensions/wiki/How-To:-Preparing-Double-Layer-Cutout-Textures)
* [How To: Created Retextured Models](https://github.com/grondag/json-model-extensions/wiki/How-To:-Creating-Retextured-Models)
* [Questions & Answers](https://github.com/grondag/json-model-extensions/wiki/Questions-&-Answers)
* [Reference: JMX Specification](https://github.com/grondag/json-model-extensions/wiki/Reference:-JMX-Specification)
* [Reference: Parent Model Library](https://github.com/grondag/json-model-extensions/wiki/Reference:-Parent-Model-Library)

See the [Renderosity Wiki](https://github.com/grondag/renderosity/wiki) for more information on rendering with the Fabric tool chain.

## Known Issues and Other Notices
* JMX requires FREX v6 or higher
* JMX requires Canvas to work with shaders.
* Required version of FREX is included with JMX for Fabric builds.

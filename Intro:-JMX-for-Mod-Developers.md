Mod Developers can use JMX to create enhanced models for modded blocks and items using the same workflow as for vanilla Minecraft models.

### Adding JMX to the Dev Environment

Add the maven repo where my libraries live to your build.gradle

```gradle
repositories {
    maven {
    	name = "ram"
    	url = "https://maven.vram.io/"
    }
}
```

And add JMX and FREX to your dependencies

```gradle
dependencies {
  modImplementation("io.vram:frex-fabric-mc118:6.0.+")
  // remove next line if you want JMX to be an optional dependency
  // The "fat" suffix causes all bundled dependencies to be included
  include("io.vram:frex-fabric-mc117:6.0.+:fat")

  modImplementation "grondag:frex-mc118:${project.frex_version}.+"
  // remove next line if you want JMX to be an optional dependency 
  include ""grondag:frex-mc118:${project.frex_version}.+"
	
  modImplementation "io.vram:jmx-mc118:1.22.+"
  // remove next line if you want JMX to be an optional dependency 
  include "io.vram:jmx-mc118:1.22.+"
}
```

JMX is built for specific Minecraft versions, indicated by `mcXXX`. Minecraft 1.17.x has tag `mc117`. 

Consult the [`gradle.properties`](https://github.com/grondag/json-model-extensions/blob/master/gradle.properties) file for the latest major.minor version numbers.


### Using JMX as an Optional Dependency

If your JSON model files include all attributes necessary for vanilla models, then JMX can be an optional dependency for your mod. (Of course, your models will not have enhanced features unless JMX is present.)

To make JMX optional, implement `grondag.jmx.api.JmxInitializer` on a class that is not referenced from any code that will run when JMX is absent.  Then add that class name as a `jmx` entry point in your `fabric.mod.json` file.    See the comments on [JmxInitializer](https://github.com/grondag/json-model-extensions/blob/master/src/main/java/grondag/jmx/api/JmxInitializer.java) for more information.
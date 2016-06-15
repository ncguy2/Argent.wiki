The Argent engine is separated into functional modules. These modules typically can be enabled as they are required, however some may depend on other modules. The depended modules should automatically be enabled by the module, but it would be a good idea to enable them manually regardless.

* Core - The basis of the engine, includes module loading, and that's about it. Does not need to be enabled manually
* Content Loading - Provides a wrapper around the libGdx AssetManager
* [Networking](https://github.com/ncguy2/Argent/wiki/Networking) - Provides an easy-to-use wrapper around [Kryonet](https://github.com/EsotericSoftware/kryonet)
* Render Pipeline - Provides an easy-to-use render pipe, allowing for custom shaders to be implemented and utilised as part of the pipe.
  * Depends on: 
    * Content Loading - For loading the shaders from file.
* VPL - A Visual Programming Language, inspired by Unreal Engine 4 blueprint scripting. It aims to provide a powerful tool that allows for anything to be done to the world, without any specific code. The graph nodes can be defined by a custom annotation (that must follow a generic pattern), allowing increased freedom in how you define the node behaviour.
  * Depends on:
    * [VisUI](https://github.com/kotcrab/vis-editor/wiki/VisUI) - will be switched to use the Argent UI once it is done.
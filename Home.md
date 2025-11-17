This repo contains unofficial builds of [OpenSpace](https://github.com/OpenSpace/OpenSpace) where all OpenGL calls which use double-precision floating point numbers (`double`) have been down-scaled to single-precision (`float`). This enables OpenSpace to run with hardware acceleration on a wider variety of hardware, like Apple silicon Macs and devices with Intel Atom graphics.

The first builds are directly based on the `feature/applesilicon` branch of OpenSpace. This branch is no longer maintained, and uses a codebase 0.19-dev with some code similar to version 0.20 of OpenSpace. Documentation for version 0.20 of OpenSpace can be [found here](https://docs.openspaceproject.com/releases-v0.20/), but please note that this single-precision build is not officially supported, and may have bugs. Most importantly, please see [this page](https://github.com/hn-88/OpenSpace-single-precision/wiki/Accuracy-loss-tests) about accuracy loss due to using single-precision vs double-precision.

Some known issues:
* Atmosphere layers have to be turned off on Intel graphics, or else the images are glitchy
* There will be precision loss for large times / distances - exact issues caused by this have not yet been quantified.
* Some assets will attempt to load online textures - like Mercury textures - which have outdated URLs, due to the codebase being from an older unsupported release. Downloading currently maintained assets and correcting URLs based on those might be the way around this.

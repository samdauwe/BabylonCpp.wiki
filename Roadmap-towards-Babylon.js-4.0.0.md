# Roadmap towards [Babylon.js 4.0.0](https://doc.babylonjs.com/whats-new)

## [ ] High level objectives
- [x] Update to Babylon.js version v4.0.0
    - [x] Core library
    - [x] glTF loader
    - [x] Inspector
    - [x] Materials library
    - [x] Procedural textures library
- [x] Full Windows support
- [ ] Full support for [glTF 2.0 model loading](https://doc.babylonjs.com/how_to/load_from_any_file_type)
- [ ] Improve [Inspector v2.0](https://doc.babylonjs.com/features/playground_debuglayer)
- [ ] Improve [feature support](https://doc.babylonjs.com/examples/):
    - [ ] Animated skeletons
    - [ ] Shadows
    - [ ] Special FX

## [ ] March 2020
- [ ] Finish Scene, Engine and Effect classes to v4.0.0
- [ ] Resolve example scenes issues
    - [ ] Debug Mesh Highlight example ([Documentation](https://doc.babylonjs.com/how_to/highlight_layer))
- [ ] Add animation blending example ([Documentation](https://doc.babylonjs.com/babylon101/animations#animation-blending))
    - [ ] Debug animation blending
- [ ] Improve animation support
    - [ ] Add [Bones 101](https://www.babylonjs-playground.com/#QY1WYT#0) example
- [ ] Update [Inspector v2.0](https://doc.babylonjs.com/features/playground_debuglayer): third iteration
    - [ ] Add texture preview
- [ ] Add [ammo.js](https://github.com/kripken/ammo.js/) to the build
- [ ] Test glTF 2.0 Sample Models
    - [ ] Simple models for testing individual features
        - [ ] [Simple Skin](https://github.com/cx20/gltf-test/tree/master/tutorialModels/SimpleSkin)
        - [ ] [Interpolation Test](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/InterpolationTest)
    - [ ] More complex models
        - [ ] [2 Cylinder Engine](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/2CylinderEngine)
        - [ ] [Reciprocating Saw](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/ReciprocatingSaw)
        - [ ] [Gearbox Assy](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/GearboxAssy)
        - [ ] [Buggy](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/Buggy)
        - [ ] [Cornell box](https://github.com/Vinc3r/cornellBox) for BabylonJS
    - [ ] [Feature Test Models](https://github.com/KhronosGroup/glTF-Sample-Models/tree/master/2.0)
- [ ] Finish materials library
    - [ ] Fix Fire Material example
    - [ ] Fix Fur Material example
- [ ] Test bigger scenes
    - [ ] [Espilit](https://www.babylonjs.com/demos/espilit/)

## [ ] February 2020
- [ ] Finish Scene class to v4.0.0
- [ ] Finish porting BabylonCpp core library to 4.1.0-beta.13 (version 13/12/2019)
- [ ] Continue work on WebAssemply POC
    - [ ] Resolve rendering issues
    - [ ] Debug asynchronous loading issues
    - [ ] ...
- [ ] Debug rendering issues in the examples

## [x] January 2020
- [x] Continue porting BabylonCpp core library to 4.1.0-beta.13 (version 13/12/2019)
- [x] Automatic sample regression tests
- [x] Investigate ANGLE support
- [x] Debug rendering issues in the examples

## [ ] December 2019
- [x] Finish Engine and Effect classes to v4.0.0
- [x] Finish update BabylonCpp core library to 4.1.0-alpha.17
- [x] Finish porting [Node Material](https://doc.babylonjs.com/how_to/node_material) 4.1.0-alpha.17 version and enable in the build
- [x] Start porting BabylonCpp core library to 4.1.0-beta.13 (version 13/12/2019)
- [x] Start work on WebAssemply POC
    - [x] Cleanup build scripts and extend for Emscripten toolchain
    - [x] Implement asynchronous loading of files
    - [x] Resolved build issues related to using Emscripten
    - [x] Add support for SDL2
    - [x] Investigate asynchronous asset loading in glTF loader

## [x] November 2019
- [x] Finish update glTF loader to version v4.0.0
- [x] Improve code quality
    - [x] Add support for clang-tidy
    - [x] Resolve warnings reported by clang-tidy
    - [x] Run clang-tidy to modernize the code
    - [x] Make samples headerless
    - [x] Fix common errors (i.e. sorting issue, issue related to removing items from vector)
    - [x] Extend babylon_stl helper function file to improve code readability
- [x] Remove hex planet generation extension because it is not support anymore
- [x] Debug not working examples
- [x] Investigate how to avoid recreating a scene when resizing the gui
- [x] Add RecastJS extension
    - [x] Add Recast Navigation dependency
    - [x] Add babylon core navigation headers
    - [x] Port RecastJSPlugin and related files
    - [x] Add [Crowds and navigation agents](https://doc.babylonjs.com/extensions/crowd) example

## [x] October 2019
- [x] Start update BabylonCpp core library to 4.1.0-alpha.17
- [x] Fix .babylon file loading issues
- [x] Fix [Inspector v2.0](https://doc.babylonjs.com/features/playground_debuglayer) scene graph
- [x] Test bigger scenes
    - [x] [Hill Valley demo](https://www.babylonjs.com/demos/hillvalley/)

## [x] September 2019
- [x] Investigate and test [BabylonNative](https://github.com/BabylonJS/BabylonNative)
- [x] Start porting [Node Material](https://doc.babylonjs.com/how_to/node_material) 4.1.0-alpha.17 version
- [x] Resolve VS2017 issues
    - [x] Enable unit tests
    - [x] Test examples

## [x] August 2019
- [x] Update BabylonCpp core library to v4.0.0 (-> 99 %)
- [x] Test offscreen rendering
- [x] Replace SampleLauncher by SampleRunner

## [x] July 2019
- [x] Update BabylonCpp core library to v4.0.0 (-> 95 %)
- [x] Remove OimoCpp

## [x] June 2019
- [x] Update BabylonCpp core library to v4.0.0 (-> 50 %)
- [x] Update [Inspector v2.0](https://doc.babylonjs.com/features/playground_debuglayer): third iteration
    - [x] Add post-processes property grids
- [x] Add Solid Particle System examples ([Documentation](https://doc.babylonjs.com/how_to/solid_particle_system))
    - [x] Buildings SPS scene
    - [x] Lighted SPS scene
- [x] Test glTF 2.0 Sample Models
    - [x] Simple models for testing individual features
        - [x] [Animated Morph Cube](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/AnimatedMorphCube)
        - [x] [Animated Morph Sphere](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/AnimatedMorphSphere)
        - [x] [Simple Morph](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/SimpleMorph)
        - [x] [Simple Material](https://github.com/cx20/gltf-test/tree/master/tutorialModels/SimpleMaterial)
        - [x] [Simple Texture](https://github.com/cx20/gltf-test/tree/master/tutorialModels/SimpleTexture)
    - [x] [PBR models](https://github.com/KhronosGroup/glTF-Sample-Models/tree/master/2.0)
    - [x] [Further PBR models](https://github.com/KhronosGroup/glTF-Sample-Models/tree/master/2.0)

## [x] May 2019
- [x] Start update BabylonCpp core library to v4.0.0 (-> 25 %)
- [x] Improve build management
    - [x] Add Clang compiler to Travis CI
    - [x] Add MacOSX target to Travis CI
- [x] Add Solid Particle System examples ([Documentation](https://doc.babylonjs.com/how_to/solid_particle_system))
    - [x] A lot of triangles with SPS (Not fully working yet!)
- [x] Test glTF 2.0 Sample Models
    - [x] Simple models for testing individual features
        - [x] [Animated Triangle](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/AnimatedTriangle)
    - [x] More complex models
        - [x] [Duck](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/Duck)



# Roadmap towards [Babylon.js 4.1.0](https://doc.babylonjs.com/whats-new)

## [ ] High level objectives
- [ ] Update to Babylon.js version v4.1.0
    - [ ] Core library
    - [ ] glTF loader
    - [ ] Inspector
    - [ ] Materials library
    - [ ] Procedural textures library
- [ ] Full support for [glTF 2.0 model loading](https://doc.babylonjs.com/how_to/load_from_any_file_type)
- [ ] Improve [Inspector v2.0](https://doc.babylonjs.com/features/playground_debuglayer)
- [ ] Improve [feature support](https://doc.babylonjs.com/examples/):
    - [ ] Animated skeletons
    - [ ] Shadows
    - [ ] Special FX

## [ ] April-... 2020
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

## [x] March 2020
- [x] Finish porting BabylonCpp core library to 4.1.0
- [x] Add class for reading and parsing the MTL file bundled with the obj file.
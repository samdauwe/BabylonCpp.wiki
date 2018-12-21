# January 2019
- [ ] Resolve VS2017 issues
    - [ ] Enable unit tests
    - [ ] Resolve compiler warnings
    - [ ] Re-enable AppVeyor builds
    - [ ] Resolve threading blocking issue in logging destructor
    - [ ] Test examples
- [ ] Fix Physically Based Rendering (PBR) example ([Documentation](https://doc.babylonjs.com/how_to/physically_based_rendering))
- [ ] Fix easing functions examples ([Documentation](https://doc.babylonjs.com/babylon101/animations#easing-functions))
- [ ] Fix not rendering shadow in shadows example ([Documentation](https://doc.babylonjs.com/babylon101/shadows))
- [ ] Add Mesh Highlight example ([Documentation](https://doc.babylonjs.com/how_to/highlight_layer))
- [ ] Add animation blending example ([Documentation](https://doc.babylonjs.com/babylon101/animations#animation-blending))
    - [ ] Fix Mixamo model loading
    - [ ] Debug animation blending

# December 2018
- [ ] Finish update to Babylon.js version v3.3
- [x] Add Follow Camera examples ([Documentation](https://doc.babylonjs.com/babylon101/cameras#followcamera))
    - [x] Follow Camera Scene with box instances
    - [x] Rollercoaster Scene
- [x] Add ENV texture loading functionality (Not working yet!)
- [ ] Finish materials library
    - [ ] Fix camera movement issue
    - [ ] Add Fire Material example
    - [ ] Add Fur Material example
- [ ] Add bones and skeletons example ([Documentation](https://doc.babylonjs.com/How_To/How_to_use_Bones_and_Skeletons))
    - [ ] Fix model loading issues
    - [ ] Debug animations

# November 2018
- [x] Integrate [JSON for Modern C++](https://github.com/nlohmann/json) for cleaner and more modern code
- [x] Add Multi-Views example ([Documentation](https://doc.babylonjs.com/how_to/how_to_use_multi-views))
- [x] Add basic [Post-processes](http://doc.babylonjs.com/how_to/How_to_use_PostProcessRenderPipeline) examples
    - [x] Black and white then blur scene
    - [x] Convolution Post-process Scene ([Documentation](https://doc.babylonjs.com/api/classes/babylon.convolutionpostprocess))
- [x] Add reflection examples ([Documentation](https://doc.babylonjs.com/how_to/reflect#reflection))
    - [x] Equirectangular map as reflection texture ([Documentation](https://doc.babylonjs.com/how_to/reflect))
    - [x] High Dynamic Range (HDR) cube texture scene ([Documentation](https://doc.babylonjs.com/how_to/reflect#hdrcubetexture))
    - [x] Spherical Reflection Texture scene ([Documentation](https://doc.babylonjs.com/how_to/reflect#spherical-reflection-texture)
    - [x] Mirrors ([Documentation](https://doc.babylonjs.com/how_to/reflect#mirrors))
- [x] Add render target texture examples
    - [x] Portals Scene
    - [x] Custom render targets
- [x] Fix [instanced based rendering](https://doc.babylonjs.com/how_to/how_to_use_instances) and add example

# October 2018
- [x] Add feature list overview page
- [x] Add examples for rendering sky boxes ([Documentation](https://doc.babylonjs.com/babylon101/environment))
    - [x] 6 sky texture based example ([Documentation](https://doc.babylonjs.com/how_to/skybox))
    - [x] DDS texture based example
- [x] Add StandardMaterial examples ([Documentation](https://doc.babylonjs.com/api/classes/babylon.standardmaterial))
    - [x] Glossiness and roughness example
    - [x] Refraction and Reflection example
- [x] Add Lens Flares example ([Documentation](https://doc.babylonjs.com/how_to/how_to_use_lens_flares))
- [x] Add Constructive Solid Geometry (CSG) example ([Documentation](https://doc.babylonjs.com/api/classes/babylon.csg))
- [x] Add Displacement map (CPU) example ([Documentation](https://doc.babylonjs.com/api/classes/babylon.mesh#applydisplacementmap))
- [x] Add Extrude polygon example ([Documentation](https://doc.babylonjs.com/api/classes/babylon.meshbuilder#extrudepolygon))
- [x] Add Raycast on height map example ([Documentation](https://doc.babylonjs.com/babylon101/raycasts))
- [x] Improve code quality
    - [x] Using std::variant instead of custom variant type
    - [x] Add [JSON for Modern C++](https://github.com/nlohmann/json) library

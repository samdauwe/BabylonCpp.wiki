# Roadmap towards Babylon.js 4.0.0

## [ ] June 2019
- [ ] Add [Sponza demo](http://www.babylonjs.com/Demos/Sponza/)
- [ ] Resolve example scenes issues
    - [ ] Fix not rendering shadow in shadows example ([Documentation](https://doc.babylonjs.com/babylon101/shadows))
    - [ ] Debug Mesh Highlight example ([Documentation](https://doc.babylonjs.com/how_to/highlight_layer))
- [ ] Add animation blending example ([Documentation](https://doc.babylonjs.com/babylon101/animations#animation-blending))
    - [ ] Debug animation blending
- [ ] Finish materials library
    - [ ] Fix camera movement issue
    - [ ] Add Fire Material example
    - [ ] Add Fur Material example
- [ ] Resolve VS2017 issues
    - [ ] Enable unit tests
    - [ ] Test examples

## [ ] May 2019
- [ ] Start update to Babylon.js version v4.0.0
- [ ] Improve build management
    - [ ] Add Clang compiler to Travis CI
    - [ ] Add MacOSX target to Travis CI
- [ ] Improve code quality
    - [ ] Improve smart pointer usage
- [ ] Add Solid Particle System examples ([Documentation](https://doc.babylonjs.com/how_to/solid_particle_system))
- [ ] Update [Inspector v2.0](https://doc.babylonjs.com/features/playground_debuglayer): third iteration
   - [ ] Add texture preview
   - [ ] Add post-process property grids
- [ ] Test glTF 2.0 Sample Models
    - [ ] Simple models for testing individual features
        - [ ] [Animated Triangle](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/AnimatedTriangle)
        - [ ] [Animated Morph Cube](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/AnimatedMorphCube)
        - [ ] [Animated Morph Sphere](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/AnimatedMorphSphere)
        - [ ] [Simple Morph](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/SimpleMorph)
        - [ ] [Interpolation Test](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/InterpolationTest)
    - [ ] More complex models
        - [ ] [Duck](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/Duck)
        - [ ] [2 Cylinder Engine](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/2CylinderEngine)
        - [ ] [Reciprocating Saw](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/ReciprocatingSaw)
        - [ ] [Gearbox Assy](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/GearboxAssy)
        - [ ] [Buggy](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/Buggy)
        - [ ] [Cornell box](https://github.com/Vinc3r/cornellBox) for BabylonJS


# Roadmap towards [Babylon.js 3.3.0](https://doc.babylonjs.com/whats-new)

## [x] April 2019
- [x] Refactor animation values update
    - [x] Remove IReflect interface
    - [x] Fix animation value getters and setters
    - [x] Fix easing functions examples ([Documentation](https://doc.babylonjs.com/babylon101/animations#easing-functions))
- [x] Fix Physically Based Rendering (PBR) examples ([Documentation](https://doc.babylonjs.com/how_to/physically_based_rendering))
    - [x] Fix PBR Metallic Roughness Material examples
    - [x] Fix PBR Specular Glossiness Material examples
- [x] Add examples:
   - [x] Morph targets example ([Documentation](https://doc.babylonjs.com/how_to/how_to_use_morphtargets))
   - [x] Glass wubble ball ([Documentation](https://doc.babylonjs.com/api/classes/babylon.abstractmesh#getverticesdata))
   - [x] Collisions Scene ([Documentation](https://doc.babylonjs.com/babylon101/cameras,_mesh_collisions_and_gravity))
- [x] Update [Inspector v2.0](https://doc.babylonjs.com/features/playground_debuglayer): second iteration
   - [x] Reimplement scene explorer
   - [x] Avoid callbacks in property lines where possible
   - [x] Resolve property grid layout issues
   - [x] Add logging tab
- [x] Add feature info to the samples page and remove 'Feature list' wiki page

## [x] March 2019
- [x] Add [glTF File Loader Plugin](https://doc.babylonjs.com/how_to/gltf)
    - [x] Port main code
    - [x] Test with glTF models ([Assets](https://github.com/KhronosGroup/glTF-Sample-Models/tree/master/2.0))
        - [x] Simple models for testing individual features
            - [x] [Triangle Without Indices](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/TriangleWithoutIndices)
            - [x] [Triangle](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/Triangle)
            - [x] [Simple Meshes](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/SimpleMeshes)
            - [x] [Simple Sparse Accessor](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/SimpleSparseAccessor)
            - [x] [Cameras](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/Cameras)
        - [x] More complex models
            - [x] [Box](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/Box)
            - [x] [Box Interleaved](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/BoxInterleaved)
            - [x] [Box Textured](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/BoxTextured)
            - [x] [Box Vertex Colors](https://github.com/KhronosGroup/glTF-Sample-Models/blob/master/2.0/BoxVertexColors)
- [x] Fix Sprites issues and add example

## [x] February 2019
- [x] Improve code quality
    - [x] Add support for async functions
- [x] Add [Inspector v2.0](https://doc.babylonjs.com/features/playground_debuglayer): first iteration
    - [x] Remove old Inspector code
    - [x] Port main BabylonJS inspector v2.0 code
    - [x] Investigate ImGui tree rendering
    - [x] Investigate how to mimic BabylonJS inspector v2.0 gui
    - [x] Add Font Awesome 5.7.0 icons
- [x] Resolve example scenes issues
    - [x] Fix 360 photos example issues ([Documentation](https://doc.babylonjs.com/how_to/360photodome))
- [x] Debug .babylon file format loading
    - [x] Fix Mixamo model loading
    
## [x] January 2019
- [x] Resolve VS2017 issues
    - [x] Resolve compiler error
    - [x] Resolve compiler warnings
    - [x] Re-enable AppVeyor builds
    - [x] Resolve threading blocking issue in logging destructor
- [x] Add core features examples
    - [x] Example of how to apply a material to individual faces ([Documentation](https://doc.babylonjs.com/how_to/createbox_per_face_textures_and_colors))
    - [x] Clip planes example ([Documentation](https://doc.babylonjs.com/how_to/clip_planes))
    - [x] Local cubemaps example ([Documentation](https://doc.babylonjs.com/how_to/reflect#cubetexture))
- [x] Add code sippets tests ([index](https://doc.babylonjs.com/snippets/))
    - [x] Minimise Vertices ([Documentation](https://doc.babylonjs.com/snippets/minimise_vertices))
    - [x] Spherical Panning ([Documentation](https://doc.babylonjs.com/snippets/sphericalpanning))
    - [x] Check When Point is Inside a Mesh ([Documentation](https://doc.babylonjs.com/snippets/isinside))
    - [x] Create Points Inside a Mesh ([Documentation](https://doc.babylonjs.com/snippets/innermeshpoints))
- [x] Debug and add .babylon file format loading examples (Dude.babylon, babylonJS_logo_v3.babylon, candle.babylon, dummy3.babylon, Rabbit.babylon, Suzanne.babylon)
- [x] Add basic bones and skeletons (rotation) example ([Documentation](https://doc.babylonjs.com/How_To/How_to_use_Bones_and_Skeletons))
    - [x] Fix model loading issues
    - [x] Debug animations

## [x] December 2018
- [x] Finish update to Babylon.js version v3.3.0
- [x] Add Follow Camera examples ([Documentation](https://doc.babylonjs.com/babylon101/cameras#followcamera))
    - [x] Follow Camera Scene with box instances
    - [x] Rollercoaster Scene
- [x] Add ENV texture loading functionality (Not working yet!)
- [x] Add 'Look at' example ([Documentation](https://doc.babylonjs.com/api/classes/babylon.abstractmesh#lookat))
- [x] Add Intersections example ([Documentation](https://doc.babylonjs.com/babylon101/intersect_collisions_-_mesh))
- [x] Add Custom postprocesses examples([Documentation](http://doc.babylonjs.com/how_to/how_to_use_postprocesses#custom-postprocesses))
    - [x] Dawn Bringer example
    - [x] Heatwave example
    - [x] RGB Shift Glitch example
- [x] Volumetric Light Scattering (Not working yet!) ([Documentation](https://doc.babylonjs.com/how_to/using_the_volumetric_lightscattering_post-process))
- [x] 360 photos example (Not working yet!) ([Documentation](https://doc.babylonjs.com/how_to/360photodome))
- [x] Add test scenes  ([Documentation](https://doc.babylonjs.com/whats-new))
    - [x] v2.2.0 demo scenes
        - [x] Edges Render Scene
    - [x] v3.0.0 demo scenes
        - [x] Ray Helper Scene
        - [x] Kernel Based Blur Scene
        - [x] Blur Mode For Mirrors Scene
        - [x] Multi Sample Render Targets Scene

## [x] November 2018
- [x] Integrate [JSON for Modern C++](https://github.com/nlohmann/json) for cleaner and more modern code
- [x] Add Multi-Views example ([Documentation](https://doc.babylonjs.com/how_to/how_to_use_multi-views))
- [x] Add basic [Post-processes](http://doc.babylonjs.com/how_to/How_to_use_PostProcessRenderPipeline) examples
    - [x] Black and white then blur scene
    - [x] Convolution Post-process Scene ([Documentation](https://doc.babylonjs.com/api/classes/babylon.convolutionpostprocess))
- [x] Add reflection examples ([Documentation](https://doc.babylonjs.com/how_to/reflect#reflection))
    - [x] Equirectangular map as reflection texture ([Documentation](https://doc.babylonjs.com/how_to/reflect))
    - [x] High Dynamic Range (HDR) cube texture scene ([Documentation](https://doc.babylonjs.com/how_to/reflect#hdrcubetexture))
    - [x] Spherical Reflection Texture scene ([Documentation](https://doc.babylonjs.com/how_to/reflect#spherical-reflection-texture))
    - [x] Mirrors ([Documentation](https://doc.babylonjs.com/how_to/reflect#mirrors))
- [x] Add render target texture examples
    - [x] Portals Scene
    - [x] Custom render targets
- [x] Fix [instanced based rendering](https://doc.babylonjs.com/how_to/how_to_use_instances) and add example

## [x] October 2018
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

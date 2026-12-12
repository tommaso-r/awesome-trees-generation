# Awesome Tree Generation [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open source projects, libraries, and tools for **digital trees** 🌳 — from procedural generation to growth simulation, reconstruction and scientific modeling.

From simple educational demos to production-ready systems. Entries end with their platform/language. A project is marked *(archived)* or *(unmaintained)* when it has had no commits for years but is kept as a classic.

![Digital forest](./digital-forest.jpg)

## Contents

- [L-Systems](#l-systems)
- [Space Colonization](#space-colonization)
- [Weber-Penn](#weber-penn)
- [Fractal and Recursive Trees](#fractal-and-recursive-trees)
- [Plugins for Engines and DCC Tools](#plugins-for-engines-and-dcc-tools)
- [Standalone Tools and Engines](#standalone-tools-and-engines)
- [Plant Growth Simulation and FSPM](#plant-growth-simulation-and-fspm)
- [Machine Learning, AI and Datasets](#machine-learning-ai-and-datasets)
- [Reconstruction from Scans](#reconstruction-from-scans)
- [Educational, 2D and ASCII](#educational-2d-and-ascii)
- [Contributing](#contributing)
- [License](#license)

## L-Systems

L-Systems are parallel rewriting systems used to model the growth of plants with formal grammars.

- **[L-Py](https://github.com/openalea/lpy)** - Open source Python version of Lindenmayer Systems, mixing L-system construction with Python modeling. *(Python, C++, OpenAlea)*
- **[l-systems](https://github.com/rodrigosetti/l-systems)** - Lindenmayer Systems implementation for modeling plant development and organism morphology. *(Python, unmaintained)*
- **[lindenmayer-systems](https://github.com/rm-hull/lindenmayer-systems)** - L-system implementation for modeling plant growth. *(Clojure, unmaintained)*
- **[Virtual Botanical Laboratory](https://github.com/htdebeer/virtual_botanical_laboratory)** - Explore plant-like shapes with L-systems from "The Algorithmic Beauty of Plants". *(JavaScript, archived)*
- **[l-system-simulator](https://github.com/johesoman/l-system-simulator)** - Graphical simulator for Lindenmayer systems. *(Haskell)*
- **[godot-procedural-tree-generation](https://github.com/AdamAllsebrook/godot-procedural-tree-generation)** - Procedural tree generation with L-Systems. *(Godot, GDScript)*
- **[l-system](https://github.com/manuelpagliuca/l-system)** - L-system generator for procedural trees, using discrete distributions to make them more believable. *(Unity, C#)*
- **[L-System-Trees](https://github.com/FrancescoGradi/L-System-Trees)** - Interactive 3D garden of L-system trees and bushes in the browser. *(JavaScript, Three.js)*
- **[vlab](https://github.com/AlgorithmicBotany/vlab)** - Virtual Laboratory and L-studio for creating and running L-system plant models (cpfg and lpfg), from the Algorithmic Botany group. *(C++)*

## Space Colonization

Space colonization algorithms simulate branching structures growing by competing for space.

- **[tree-gen (Sapienza)](https://github.com/dsforza96/tree-gen)** - Parallel tool for procedural tree generation with space colonization, built on Yocto/GL. *(C++)*
- **[Procedural-Trees](https://github.com/MFry/Procedural-Trees)** - Implementation of the space colonization algorithm for procedurally generated trees. *(Java, unmaintained)*
- **[SpaceColonizationTreeGeneration](https://github.com/iblancas/SpaceColonizationTreeGeneration)** - 3D tree generation with Space Colonization, Generalized Cylinders and B-Splines. *(Python)*
- **[procedural_tree_generator](https://github.com/bebbo203/procedural_tree_generator)** - Space colonization for various tree types, using Yocto/GL. *(C++)*
- **[Trees](https://github.com/BastiaanOlij/Trees)** - Straightforward implementation of the Space Colonization Algorithm. *(C++, OpenGL, unmaintained)*
- **[2d_tree_generation](https://github.com/panahiparham/2d_tree_generation)** - Simplified 2D implementation of space colonization for tree generation. *(Python)*
- **[SpaceColonisationTree (Unity)](https://github.com/cecarlsen/dk.cec.plot/blob/main/Samples~/04%20Classics/SpaceColonisationTree/ExemplifySpaceColonisationTree.cs)** - Sample in the dk.cec.plot package, based on "Modeling Trees with a Space Colonization Algorithm". *(Unity, C#)*
- **[Space-Colonization-Tree](https://github.com/bnelo12/Space-Colonization-Tree)** - Space colonization with Gloss rendering and configurable parameters. *(Haskell, unmaintained)*
- **[spacetree](https://github.com/varkenvarken/spacetree)** - Blender add-on that creates tree objects with the space colonization algorithm. *(Blender, Python, unmaintained)*

## Weber-Penn

Parametric tree generation based on Weber & Penn's 1995 model.

- **[Arbaro](https://github.com/wdiestel/arbaro)** - Weber & Penn implementation with POV-Ray output and XML parameters. *(Java)*
- **[weberpenn](https://github.com/openalea/weberpenn)** - Extension of the Weber & Penn model, integrated with OpenAlea. *(Python)*
- **[Sapling Tree Gen](https://extensions.blender.org/add-ons/sapling-tree-gen/)** - Official Blender extension for parametric trees and shrubs with leaves, armature and wind animation. *(Blender, Python)*

## Fractal and Recursive Trees

- **[FractalTree](https://github.com/CorentinTh/FractalTree)** - Recursive fractal tree generator. *(JavaScript, unmaintained)*
- **[fractal-tree](https://github.com/sidx2/fractal-tree)** - Fractal tree generation on HTML5 canvas. *(JavaScript)*

## Plugins for Engines and DCC Tools

- **[Mtree](https://github.com/MaximeHerpin/modular_tree)** - Library for making 3D trees, shipped as a Blender add-on; the C++ library can be used separately. *(Blender, C++)*
- **[tree-gen (Blender)](https://github.com/friggog/tree-gen)** - Procedural tree modeling based on Weber & Penn principles. *(Blender, Python)*
- **[unity-procedural-tree](https://github.com/mattatz/unity-procedural-tree)** - Procedural tree builder for Unity. *(Unity, C#)*
- **[gdTree3D](https://github.com/JekSun97/gdTree3D)** - Plugin for procedural 3D trees of varying complexity. *(Godot, C++)*
- **[Cosmo Tree Gen](https://github.com/FrogCosmonaut/cosmo_tree_gen)** - Live in-editor tree generator with presets and glTF export with LODs and collisions. *(Godot 4, GDScript)*
- **[ProceduralTreeGenerator](https://github.com/ayilinkou/ProceduralTreeGenerator)** - Procedural tree plugin using L-systems, randomness and graphs. *(Unreal Engine 5, C++)*
- **[ez-tree](https://github.com/dgreenheck/ez-tree)** - Procedural tree generator with dozens of tunable parameters; [live editor](https://www.eztree.dev). *(JavaScript, Three.js)*
- **[SeedThree](https://github.com/SkyeShark/SeedThree)** - Procedural tree and plant generator with 38 species and glTF export. *(Three.js, WebGPU, alpha)*
- **[proctree.js](https://github.com/supereggbert/proctree.js)** - Procedural tree creation library; the original behind several ports. *(JavaScript, WebGL, unmaintained)*

## Standalone Tools and Engines

- **[proctree](https://github.com/jarikomppa/proctree)** - Fast C++ port of proctree.js with the HappyTree editor. *(C++, unmaintained)*
- **[ngPlant](https://github.com/stager13/ngplant)** - Open source plant modeling tool for parametric tree design. *(C++, unmaintained)*
- **[TinyEngine Tree Example](https://github.com/weigert/TinyEngine/blob/master/examples/6.0_Tree/main.cpp)** - Procedural tree example for the TinyEngine OpenGL wrapper. *(C++)*
- **[EvoEngine](https://github.com/edisonlee0212/EvoEngine)** - Early-stage Vulkan application and rendering framework with domain packages for procedural trees, ecosystems and strand modeling. *(C++)*

## Plant Growth Simulation and FSPM

- **[PlantSimEngine.jl](https://github.com/VirtualPlantLab/PlantSimEngine.jl)** - Julia framework to build functional-structural plant models. *(Julia)*
- **[Helios](https://github.com/PlantSimulationLab/Helios)** - Open source 3D simulator of plants and their environment: radiation, photosynthesis, energy balance, synthetic LiDAR. *(C++, Python API)*
- **[ForestVegetationSimulator](https://github.com/USDAForestService/ForestVegetationSimulator)** - Forest growth and yield models maintained by the USDA Forest Service. *(Fortran)*
- **[PlantGL](https://github.com/openalea/plantgl)** - Graphic toolkit to create, simulate and analyze 3D virtual plants. *(C++, Python, OpenAlea)*
- **[trees](https://github.com/lutzer/trees)** - Tree growth simulation and visualisation. *(C++, openFrameworks, unmaintained)*

## Machine Learning, AI and Datasets

- **[TreeSketchNet](https://github.com/Unibas3D/TreeSketchNet)** - Deep neural network that turns sketches into 3D tree meshes through Weber & Penn parameters; University of Basilicata. *(Python)*
- **[SimpleSynthTree](https://github.com/mitchbryson/SimpleSynthTree)** - Generates synthetic tree point clouds for deep learning training. *(Python)*
- **[Latent L-systems](https://github.com/JaeLee18/ACM-TOG-Latent-L-systems-Transformer-based-Tree-Generator)** - Official code of "Latent L-systems: Transformer-based Tree Generator" (ACM TOG 2024). *(Python)*
- **[Tree-D Fusion](https://github.com/JaeLee18/TreeDFusion_ECCV24)** - ECCV 2024: simulation-ready tree dataset from single images with diffusion priors. *(Python)*
- **[Plant-Recon-25](https://github.com/RyuZhihao123/Plant-Recon-25)** - Code of "Neural Hierarchical Decomposition for Single Image Plant Modeling" (CVPR 2025). *(Python, C#)*

## Reconstruction from Scans

- **[AdTree](https://github.com/tudelft3d/AdTree)** - Accurate, detailed, automatic modelling of laser-scanned trees from point clouds. *(C++)*
- **[TreeQSM](https://github.com/InverseTampere/TreeQSM)** - Quantitative Structure Models of single trees from laser scanner data. *(MATLAB)*
- **[TreeStructor](https://github.com/lewkesy/treestructor_official)** - Forest reconstruction with neural ranking (IEEE TGRS 2025). *(Python)*

## Educational, 2D and ASCII

- **[lsystems](https://github.com/zac-garby/lsystems)** - Simple L-systems in Python, written for a Computerphile video. *(Python)*
- **[lindenmayer.py](https://github.com/python/cpython/blob/main/Lib/turtledemo/lindenmayer.py)** - Turtle demo drawing kolam patterns with L-systems (not trees, a classic L-system example). *(Python)*
- **[PyBonsai](https://github.com/Ben-Edwards44/PyBonsai)** - Procedural ASCII art trees in the terminal. *(Python)*

---

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.
All suggestions must follow the [awesome manifesto](https://github.com/sindresorhus/awesome/blob/main/awesome.md).

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

Released under [Creative Commons Zero](LICENSE) (CC0 1.0 Universal).

# Awesome Tree Generation [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of open source projects, libraries, and tools for **digital trees** 🌳 — from procedural generation to growth simulation and scientific modeling. This collection spans from simple educational demos to production-ready systems.

## Local source backup

The latest local source snapshot is preserved in [`backup/local-2026-09-24`](https://github.com/tommaso-r/awesome-trees-generation/tree/backup/local-2026-09-24). The setup and feature descriptions below refer to that snapshot where it differs from the default branch. Original local branches are preserved under `backup/local-2026-09-24-branches/`; additional worktree snapshots use the `backup/local-2026-09-24-worktrees/` prefix when present. Dependencies, generated output, local tool state and credentials are not part of the backup.

![Digital forest](./digital-forest.jpg)

## Contents

- [🌿 L-Systems (Lindenmayer Systems)](#l-systems-lindenmayer-systems)
- [🌳 Space Colonization Algorithms](#space-colonization-algorithms)
- [🕸 Weber–Penn Algorithms](#weber–penn-algorithms)
- [🤖 Machine Learning and AI Approaches](#machine-learning-and-ai-approaches)
- [🌀 Fractal-Based Generation](#fractal-based-generation)
- [🎮 Game Development Tools](#game-development-tools)
- [📐 3D Modeling and Visualization](#3d-modeling-and-visualization)
- [🏛 Libraries and Frameworks](#libraries-and-frameworks)
- [🌱 Educational and Beginner Projects](#educational-and-beginner-projects)
- [✏️ ASCII and 2D Generation](#ascii-and-2d-generation)
- [🤝 Contributing](#contributing)
- [📜 License](#license)

---

## L-Systems (Lindenmayer Systems)

L-Systems are parallel rewriting systems used to model the growth processes of plants using formal grammars.

- **[L-Py](https://github.com/openalea/lpy)** - An open source Python version of the Lindenmayer Systems. Complete simulation software that mixes L-systems construction with Python high-level modeling language.
- **[l-systems](https://github.com/rodrigosetti/l-systems)** - Lindenmayer Systems implementation for modeling plant development and organism morphology.
- **[lindenmayer-systems](https://github.com/rm-hull/lindenmayer-systems)** - L-system implementation in Clojure for modeling plant growth processes and morphology.
- **[Virtual Botanical Laboratory](https://github.com/htdebeer/virtual_botanical_laboratory)** - Virtual laboratory for exploring plant-like shapes using L-systems from "The Algorithmic Beauty of Plants".
- **[l-system-simulator](https://github.com/johesoman/l-system-simulator)** - Graphical simulator for Lindenmayer systems.
- **[lindenmayer.py](https://github.com/python/cpython/blob/main/Lib/turtledemo/lindenmayer.py)** - Python turtle demo implementing Kolam patterns using L-systems.
- **[Lindenmayer Sand Table Pattern](https://github.com/markroland/sand-table-pattern-maker/blob/main/src/js/patterns/Lindenmayer.js)** - JavaScript implementation of space-filling curves using L-systems.
- **[godot-procedural-tree-generation](https://github.com/AdamAllsebrook/godot-procedural-tree-generation)** - Procedural tree generation using L-Systems in Godot Engine.
- **[l-system](https://github.com/manuelpagliuca/l-system)** - Unity project implementing L-systems for realistic procedural tree generation.
- **[L-System-Trees](https://github.com/FrancescoGradi/L-System-Trees)** - Web application for generating interactive 3D trees using L-systems.

## Space Colonization Algorithms

Space colonization algorithms simulate the growth of branching structures by competing for space resources.

- **[tree-gen](https://github.com/dsforza96/tree-gen)** - Parallel C++ tool for procedural tree generation using space colonization algorithm with Yocto/GL.
- **[Procedural-Trees](https://github.com/MFry/Procedural-Trees)** - Implementation of the space colonization algorithm to create procedurally generated trees.
- **[SpaceColonizationTreeGeneration](https://github.com/IgnacioBlancasRodriguez/SpaceColonizationTreeGeneration)** - 3D tree generation using Space Colonization Algorithm, Generalized Cylinders and B-Splines.
- **[procedural_tree_generator](https://github.com/bebbo203/procedural_tree_generator)** - Space colonization algorithm implemented using Yocto/GL for various tree types.
- **[Trees](https://github.com/BastiaanOlij/Trees)** - Implementation of the Space Colonization Algorithm in multiple languages.
- **[2d_tree_generation](https://github.com/panahiparham/2d_tree_generation)** - Simplified 2D implementation of space colonization algorithm for tree generation.
- **[SpaceColonisationTree (Unity)](https://github.com/cecarlsen/dk.cec.plot/blob/main/Samples~/04%20Classics/SpaceColonisationTree/ExemplifySpaceColonisationTree.cs)** - Unity implementation based on "Modeling Trees with a Space Colonization Algorithm" paper.
- **[Space-Colonization-Tree](https://github.com/bnelo12/Space-Colonization-Tree)** - Haskell implementation of the space colonization algorithm with Gloss rendering and configurable parameters.

## Weber–Penn Algorithms

Parametric tree generation approaches based on Weber & Penn’s 1995 model.

- **[Arbaro](https://github.com/wdiestel/arbaro)** - Java implementation of Weber & Penn with POV-Ray output and XML parameters.
- **[weberpenn](https://github.com/openalea/weberpenn)** - Python implementation of the Weber & Penn model integrated with OpenAlea.
- **[TreeSketchNet](https://github.com/Unibas3D/TreeSketchNet)** - Deep neural network for generating 3D meshes from sketches using Weber & Penn parameters.

## Machine Learning and AI Approaches

AI and machine learning methods for tree generation, including neural networks and deep learning approaches.

- **[EvoEngine](https://github.com/edisonlee0212/EvoEngine)** - Self-organizing trees implementation using C++20 and OpenGL 4.6, based on neural network approaches based on Purdue University's DeepTree publication.

## Particle Systems

Approaches based on particle transport and natural phenomena for simulating plant structures.

- **[trees](https://github.com/lutzer/trees)** - Tree growth simulation and visualization using openFrameworks with 3D rendering and GUI.

## Fractal-Based Generation

Tree generation using fractal geometry and recursive algorithms.

- **[FractalTree](https://github.com/CorentinTh/FractalTree)** - Recursive fractal tree generator in JavaScript.
- **[Recursive-fractal-tree](https://github.com/RipplB/Recursive-fractal-tree)** - Fractal tree with GUI window for dynamic property changes.
- **[fractal-tree](https://github.com/sidx2/fractal-tree)** - Visually stunning fractal tree generation using JavaScript and HTML5 canvas.
- **[Fractal-Tree-Python](https://github.com/mehransab101/Fractal-Tree-Python)** - Fractal tree using recursive method and turtle graphics.

## Game Development Tools

Tree generation tools specifically designed for game engines and interactive applications.

- **[unity-procedural-tree](https://github.com/mattatz/unity-procedural-tree)** - Procedural tree builder for Unity Engine.
- **[gdTree3D](https://github.com/JekSun97/gdTree3D)** - Plugin for procedural generation of 3D trees for Godot Engine.
- **[ez-tree](https://github.com/dgreenheck/ez-tree)** - Procedural tree generator written in JavaScript and Three.js with dozens of tunable parameters.
- **[tree-gen](https://github.com/friggog/tree-gen)** - Blender plugin for procedural tree modeling based on Weber & Penn principles.
- **[tree-simulation](https://github.com/MaciejPel/tree-simulation)** - Tree growth simulation in C++ with OpenGL rendering.
- **[proctree](https://github.com/jarikomppa/proctree)** - High-performance procedural 3D tree mesh generator in C++.

## 3D Modeling and Visualization

Tools for creating 3D tree models and visualizations.

- **[TinyEngine Tree Example](https://github.com/weigert/TinyEngine/blob/master/examples/6.0_Tree/main.cpp)** - Procedural tree generation example using TinyEngine graphics library.

## Libraries and Frameworks

Libraries and frameworks for generating synthetic tree data and forest growth simulations.

- **[SimpleSynthTree](https://github.com/mitchbryson/SimpleSynthTree)** - Python library for generating synthetic point clouds of trees for deep learning training.
- **[ForestVegetationSimulator](https://github.com/USDAForestService/ForestVegetationSimulator)** - Family of forest growth simulation models maintained by the USDA Forest Service.
- **[PlantSimEngine.jl](https://github.com/VirtualPlantLab/PlantSimEngine.jl)** - Scientific Julia framework for advanced plant growth simulation and ecosystem interactions (FSPM).
- **[Helios](https://github.com/PlantSimulationLab/Helios)** - C++ library for plant simulation and modeling.
- **[ngPlant](https://github.com/stager13/ngplant)** - Open source plant modeling tool focused on parametric tree design.

## Educational and Beginner Projects

Simple implementations perfect for learning tree generation concepts.

- **[lsystems](https://github.com/zac-garby/lsystems)** - Simple L-systems implementation in Python for educational purposes.

## ASCII and 2D Generation

Text-based and 2D tree generation tools.

- **[PyBonsai](https://github.com/Ben-Edwards44/PyBonsai)** - Generate procedural ASCII art trees in the terminal.

---

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.  
All suggestions must follow the [awesome manifesto](https://github.com/sindresorhus/awesome/blob/main/awesome.md).

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](http://creativecommons.org/publicdomain/zero/1.0/)  
Released under Creative Commons Zero.

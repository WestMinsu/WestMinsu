<h1 align="center">Minsu Seo</h1>

<p align="center">
  <b>Game Programmer</b><br>
  C++ · Unreal Engine 5 · Game Systems · Graphics Programming
</p>

## Projects

### [Deft Blade](https://github.com/WestMinsu/DeftBlade)

A third-person single-player action game with aerial combat, weapon switching, and timing-based parries.

- Reused a C++ combat component for player and enemy attacks. Built data-driven combo branches, a one-slot input buffer, and mid-combo weapon switching.
- Sampled montage poses between frames and used sphere sweeps along the blade path to detect hits during short attack windows.
- Coordinated enemy spacing and attack timing, and implemented boss attack selection and checkpoint retries.

**Tech:** Unreal Engine 5, C++

**Gameplay:** [Watch on YouTube](https://www.youtube.com/watch?v=gXJcd9RkNq8)

### Arsenal

An Unreal Engine 5 multiplayer FPS with a loadout system where the value of a defeated player's equipment becomes the opposing team's score.

- Implemented AI players using Blackboard and Behavior Tree.
- Worked with Dedicated Server, replication, and Epic Online Services.
- Implemented data saving, in-game UI, post-processing effects, and destructible objects using Chaos Destruction.

**Tech:** Unreal Engine 5, C++

### [Arcane Edge](https://github.com/WestMinsu/AlphaEngineProject)

A C++ 2D side-scrolling run-and-gun game where the player switches weapons according to enemy attributes.

- Implemented AABB collision without an external physics library.
- Implemented player movement, attacks, boss patterns, UI, and score saving/loading.
- Developed as the lead of a two-person team.

**Tech:** C++

### [DXR Path Tracer](https://github.com/WestMinsu/DXRPathTracer)

A real-time path tracer implemented with DirectX 12 and DirectX Raytracing.

- PBR path tracing, multi-bounce, NEE, MIS, and GGX BRDF sampling.
- Temporal reconstruction, history validation, disocclusion handling, and À-Trous filtering.
- Dynamic scenes, skeletal animation, GPU profiling, and shader optimization.

**Tech:** C++, DirectX 12, DXR, HLSL

### [WestEngine](https://github.com/WestMinsu/WestEngine)

A DirectX 12 / Vulkan dual-backend real-time rendering engine built around a shared RHI.

- Unified RHI, bindless resources, Render Graph, and GPU-driven rendering.
- Deferred PBR pipeline and a shared Slang shader pipeline for DXIL and SPIR-V.
- Amazon Lumberyard Bistro scene: 2.84M triangles, DX12 272.3 FPS, Vulkan 279.4 FPS on RTX 3060.

**Tech:** C++, DirectX 12, Vulkan, Slang


### [Portfolio Website](https://westminsu.github.io/Portfolio/)

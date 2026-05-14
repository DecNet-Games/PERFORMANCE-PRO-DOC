---
layout: default
title: Memory Management
parent: Features
nav_order: 4
---

# Memory Management

Tracking memory usage in Unity can be difficult. The built-in Profiler shows a snapshot, but it doesn't help you find the source of the bloat.

## Real-time Asset Tracking
Performance Pro's Memory Module provides a live view of your project's asset footprint.

### Features
- **Asset Heatmap**: See which assets (Textures, Meshes, Audio) are consuming the most memory.
- **Duplicate Detection**: Find identical assets that are imported multiple times under different names.
- **VRAM vs RAM**: Understand which assets are sitting in system RAM and which are on the GPU.
- **Audio Optimization**: Identify audio clips that should be "Compressed in Memory" vs "Streaming".

---

# Occlusion & Culling
{: .no_toc }

Don't render what you can't see.

## Visibility Setup
Performance Pro automates the tedious setup required for Unity's Occlusion Culling.
- **Static Flagging**: Automatically identifies occluders and occludees.
- **Bake Helper**: Configures the optimal bake settings for your scene size.
- **Distance Culling**: Sets up Layer Cull Distances to skip rendering small objects at a distance.

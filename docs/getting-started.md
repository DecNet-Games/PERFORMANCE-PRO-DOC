---
layout: default
title: Getting Started
nav_order: 2
permalink: /docs/getting-started
---

# Getting Started

Welcome to **Performance Pro**. This guide will help you understand the core concepts of the tool and how to perform your first optimization scan.

## Core Concepts

Performance Pro is built around the idea of **Modules**. Each module handles a specific area of Unity performance:

1.  **Batching**: Focuses on reducing Draw Calls and SET-PASS calls.
2.  **LOD**: Automates the creation of Level-of-Detail groups.
3.  **Textures**: Manages VRAM usage and import settings.
4.  **Memory**: Monitors the footprint of your assets.
5.  **Occlusion**: Sets up visibility culling for complex scenes.
6.  **Shaders**: Analyzes shader variants and complexity.

## Your First Scan

1.  Open the Performance Pro window via `Tools > Performance Pro > Optimizer Window`.
2.  Select the **Dashboard** tab.
3.  Click **"Run Full Project Scan"**.
4.  Wait for the engine to analyze your assets and scenes.
5.  Review the **Issue List**.

## Understanding Issues

Each issue found by Performance Pro is categorized by severity:

- **Critical (Red)**: Immediate impact on FPS (e.g., 4K uncompressed textures, missing LODs on high-poly meshes).
- **Warning (Yellow)**: Potential optimizations (e.g., textures missing MipMaps, static objects not marked for batching).
- **Info (Blue)**: General suggestions for best practices.

> ### Pro Tip
> You can click on any issue to highlight the offending asset in the Project view or Scene hierarchy.

## The "Fix All" Workflow

For many issues, Performance Pro offers a "Fix" button. 
- **Individual Fix**: Resolve a single issue.
- **Bulk Fix**: Select multiple issues and fix them all at once.
- **Smart Fix**: The tool intelligently applies the best settings based on your current platform.

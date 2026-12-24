# Rendering · Vulkan

## Reproduce the pavilion comparison

Hold the camera and exposure constant. Compare low sun against overcast light before changing surface coverage. Watch the specular response of paving, the shadow under the pavilion and distant contrast. Wetness and snow coverage describe receiver materials. They do not prove that a precipitation particle system is active.

[Dusk](https://github.com/YoungJibbit95/Novacore-Engine/blob/main/docs/screenshots/pavilion-dusk.webp) · [Snow](https://github.com/YoungJibbit95/Novacore-Engine/blob/main/docs/screenshots/pavilion-snow.webp) · [Solar time and cloud transport](https://github.com/YoungJibbit95/Novacore-Engine/pull/191)

For a cost comparison, lock the route, resolution, AA and texture budget. Record wall time, CPU recording time, GPU world and shadow passes, resident images and rejected draws. Change one override at a time and restore the scene before the next test.

<p align="center"><img src="https://raw.githubusercontent.com/YoungJibbit95/Novacore-Engine/main/docs/branding/documentation.svg" alt="NovaCore technical reference" width="1040"></p>

<p align="center"><img src="https://raw.githubusercontent.com/YoungJibbit95/Novacore-Engine/main/docs/branding/diagrams/rendering.svg" alt="Rendering data flow: CPU assets → Resources → Frame data → Present" width="1040"></p>

<sub>Presentation is extracted data, never authoritative gameplay.</sub>

> Render extracted presentation data through explicitly owned GPU resources.

[Handbook home](https://github.com/YoungJibbit95/Novacore-Engine/wiki/Home) · [Getting started](https://github.com/YoungJibbit95/Novacore-Engine/wiki/Getting-Started) · [Architecture](https://github.com/YoungJibbit95/Novacore-Engine/wiki/Architecture) · [Validation](https://github.com/YoungJibbit95/Novacore-Engine/wiki/Validation)

---

## Rendering data flow

```mermaid
flowchart LR
    G["Game / editor"] --> F["RenderFrameInfo"]
    A["CPU meshes and materials"] --> H["Mesh resources / handles"]
    H --> F
    F --> R["Renderer"]
    R --> V["Vulkan backend"]
    R --> D["Debug / null path"]
    V --> P["Swapchain presentation"]
```

## Implemented interfaces and paths

| Layer | Entry point |
| :--- | :--- |
| Public renderer | [Renderer.hpp](https://github.com/YoungJibbit95/Novacore-Engine/blob/main/engine/include/novacore/render/Renderer.hpp) — frame data, mesh handles, camera, sky, lighting, backend stats |
| Mesh data | [Mesh.hpp](https://github.com/YoungJibbit95/Novacore-Engine/blob/main/engine/include/novacore/render/Mesh.hpp) |
| Vulkan backend | [Private render implementation](https://github.com/YoungJibbit95/Novacore-Engine/tree/main/engine/src/render) — device/swapchain, frame submission, uploads and lifecycle |
| Materials and shadows | [VulkanMaterialTextures.cpp](https://github.com/YoungJibbit95/Novacore-Engine/blob/main/engine/src/render/vulkan/materials/VulkanMaterialTextures.cpp) · [VulkanDirectionalShadowMap.cpp](https://github.com/YoungJibbit95/Novacore-Engine/blob/main/engine/src/render/vulkan/passes/shadows/VulkanDirectionalShadowMap.cpp) |
| UI | [UiDrawData.hpp](https://github.com/YoungJibbit95/Novacore-Engine/blob/main/engine/include/novacore/render/UiDrawData.hpp) · [UI geometry adapter contract](https://github.com/YoungJibbit95/Novacore-Engine/blob/main/docs/ui/UI_GEOMETRY_ADAPTER.md) |
| Shaders | [GLSL shader sources](https://github.com/YoungJibbit95/Novacore-Engine/tree/main/shaders) |

Current foundations include GPU mesh resources, world and first-person layers, sky/lighting, material paths, directional/contact-shadow paths, indexed UI geometry and renderer diagnostics. Availability and acceptance depend on the chosen profile, assets and backend.

## GPU lifecycle contracts

- CPU import is independent of GPU resource creation; game code uses handles rather than Vulkan objects.
- Update dynamic resources through the renderer's explicit API.
- In-flight resources must stay alive until their referencing work is complete.
- Per-frame fences and per-image presentation semaphores have distinct ownership. Swapchain recreation must retire dependent resources safely.
- Renderer extraction consumes presentation data; it does not own ECS or simulation.

## Debug and validation workflow

| Symptom | Inspect |
| :--- | :--- |
| Blank scene | Backend name, readiness, camera and submitted geometry |
| Incorrect normals/materials | Imported transforms, material factors/textures and debug view |
| Missing shadows | Light/shadow configuration, actual recorded draw/readiness stats |
| Resize/device issues | Swapchain lifecycle, framebuffer extent and validation output |
| Frame-time regression | Reproduce same scene, resolution, profile, hardware and revision; separate CPU and GPU timing |

Use [Validation](https://github.com/YoungJibbit95/Novacore-Engine/wiki/Validation) for the evidence standard. The [renderer design notes](https://github.com/YoungJibbit95/Novacore-Engine/blob/main/docs/02_RENDERER_VULKAN.md) include historical render-graph and descriptor ambitions; they are **not** a promise that those systems exist or permission to introduce a new render graph.

The long-term visual direction includes richer materials, lighting, shadows and post-processing with measured performance. Implement incrementally under [the modular architecture rules](https://github.com/YoungJibbit95/Novacore-Engine/blob/main/docs/architecture/MODULAR_ARCHITECTURE.md).

---

← [World Editor / map authoring](https://github.com/YoungJibbit95/Novacore-Engine/wiki/World-Editor) · [Handbook home](https://github.com/YoungJibbit95/Novacore-Engine/wiki/Home) · [Physics](https://github.com/YoungJibbit95/Novacore-Engine/wiki/Physics) →

# GameTranslator

**You know 😄**

GameTranslator is a native compatibility and graphics-translation project for Windows 10, Windows 11 and Linux. It aims to run a console game on PC hardware from AMD, NVIDIA and Intel through its own translation layer, using Vulkan as the shared graphics API. On Windows it does not depend on Wine or Proton. On Linux, the Windows build currently runs under Wine 11.22 with RADV; a native Linux build is not complete.

> **Project status (2026-12-01):** The title's own code and shaders execute on the GPU, with native RDNA2 programs translated to SPIR-V at runtime. Menus render completely, including backgrounds; intro video, credits and title cards render. Story mode runs and game packs stream through DirectStorage. One Linux test reached the first playable section: player movement and sound worked, but the image was white. The world reaches the G-buffer stage, but the final picture remains dark or a flat colour because building walls are missing from the G-buffer and HDR scene-colour targets remain zero. Story performance remains very low and runs can end with a memory-pool bad-pointer crash. **The game is not yet playable.**

## Progress towards "playable with all features" (AMD Radeon RX 9060 XT)

**Overall: ~47% (estimate, 2026-12-01; was ~33% on 2026-11-26)**

```text
[█████████           ] 47%
```

This is an engineering estimate, not a benchmark or official PortWatch score. Each area is weighted by its expected share of the total work, and completion is judged by what has been tested on real hardware. Areas that exist only on paper count as 0%. The estimate changes as implementation and testing clarify the remaining work.

## Project goals

- Implement compatibility between console system functionality and PC.
- Translate console graphics functionality into a PC graphics backend, using Vulkan as the common target where practical.
- Translate native RDNA2 shaders to SPIR-V at runtime.
- Support AMD, NVIDIA and Intel graphics hardware, including vendor-specific paths where required.
- Address CPU-side platform compatibility, resource management, memory behaviour and texture handling.
- Develop a portable application with configurable game paths and an in-game diagnostic overlay.

## Current development status

| Component / feature | Current status |
|---|---|
| Core loader and imports | Implemented and tested; further work remains |
| Vulkan graphics backend | Active development; used in current tests |
| Native RDNA2 shader translation to SPIR-V | Working on real hardware |
| Menus and menu backgrounds | Render completely |
| Intro video, credits and title cards | Render |
| Story mode startup | Reached |
| DirectStorage pack streaming | Working in current tests |
| Initial game-world rendering | Reaches G-buffer; final image incomplete |
| ExecuteIndirect (all five argument types) | Executing |
| DispatchMesh and mesh shaders | Executing |
| Depth passes | Executing |
| G-buffer completeness | Major geometry issues remain |
| HDR lighting and materials | Not correct; scene-colour targets remain zero in current investigation |
| Audio and player input | Sound and movement worked in one first-playable-section test; broader verification remains |
| Long-term stability | Memory-pool crashes remain |
| Native Linux build | Not complete; current Linux testing uses the Windows build through Wine 11.22 with RADV |
| Fully playable gameplay | Not reached |

## What is already working

- The title's code and translated shaders execute on the GPU.
- Native RDNA2 programs are translated to SPIR-V at runtime.
- Menus and backgrounds render completely.
- Intro video, intro credits and title cards render.
- Story mode starts and game packs stream through DirectStorage.
- The cutscene camera moves and the world reaches the G-buffer stage.
- ExecuteIndirect supports all five argument types.
- DispatchMesh, mesh shaders and depth passes execute.
- GPU self-tests pass in recorded tests: 32/32 on RTX 5060 and all tests on RX 9060 XT.
- The debug overlay reports FPS, elapsed time, frame times, CPU/GPU load and VRAM.
- German and English CLI language support is tested.
- Portable configuration and launcher commands are tested.
- Zen 2 instruction emulation allows older CPUs without CLWB, CLZERO and MONITORX/MWAITX to run the relevant code paths; a 600-second test on a Broadwell Xeon completed without a crash.

## First playable-section test

One Linux test reached a section where the player could move and sound played (RX 9060 XT, run dated 2026-11-28, approximately 273–305 seconds into the run). However, the picture was white. This is an important functional milestone, but it does **not** mean the game is playable: normal world rendering remains broken and the result has not yet been reproduced as a stable playable session.

## Current blockers

- Large surfaces, especially building walls, are missing from the G-buffer.
- HDR scene-colour targets remain all zero even though light-volume, sky and geometry draws are issued.
- The final image can remain a flat dark colour; occasional red frames have also been observed.
- Story performance is currently around 0.4–3 FPS on RX 9060 XT and 7–12 FPS on RTX 4060 Ti in recorded tests.
- A bad-pointer / double-release crash in the title's lock-free memory pool occurs in some runs after several minutes.
- Story audio and input require broader verification.
- Intel Arc has not yet reached the story section.
- Native Linux support is not complete.

## Hardware and test matrix

### AMD

- **Radeon RX 9060 XT – 16 GB VRAM**
  - Platform: CachyOS Linux, Wine 11.22, RADV
  - Status: Primary AMD test system. Menus, intro credits and title cards render. The first playable section was reached once, but the picture was white. Story world reaches the G-buffer, with missing walls and dark output. Some runs encounter a memory-pool crash after approximately 194–281 seconds.

### NVIDIA

- **GeForce RTX 4060 Ti – 16 GB VRAM**
  - Platform: Windows, driver 621.40
  - Status: Primary NVIDIA test system. Menus, loading and story run; story performance is approximately 7–12 FPS. Some runs encounter a bad-pointer crash after approximately 173–182 seconds.
- **GeForce RTX 5060 – 8 GB VRAM**
  - Platform: Windows 10 22H2, driver 621.24
  - Status: Earlier NVIDIA development card, replaced by the RTX 4060 Ti as the primary NVIDIA test card. Reached the story world at approximately 2–5 FPS without device loss; a driver crash in translated shaders was fixed during testing.
- **GeForce RTX 2060 – 12 GB VRAM**
  - Status: Awaiting testing.

### Intel

- **Arc A750 – 8 GB VRAM**
  - Platform: Windows 11 virtual machine, driver 32.0.101.9175
  - Status: Active compatibility testing. Zen 2 instruction emulation and an Intel pipeline-cache driver workaround are implemented. Tests ran for 600 seconds without a crash or device loss, but the story section has not yet been reached. Default FIFO presentation measured approximately 7.3–7.8 FPS while loading; setting `GT_VSYNC=0` (IMMEDIATE presentation) measured approximately 59–60 FPS in the same loading scenario. Mesh-shader support remains to be tested on Intel.

The hardware matrix is a development test record, not a compatibility guarantee. Results differ by driver, operating system, API path, build, presentation mode and test conditions.

## Recorded performance

These are single-run development measurements, not standardized benchmarks. No upscaling or frame generation was used.

| GPU | Menus | Loading | Story |
|---|---:|---:|---:|
| AMD Radeon RX 9060 XT (Linux/Wine) | 160–1000 FPS | Not measured | 0.4–3 FPS |
| NVIDIA GeForce RTX 4060 Ti 16 GB (Windows) | Around 60 FPS | 22–38 FPS | 7–12 FPS |
| NVIDIA GeForce RTX 5060 8 GB (Windows, replaced) | 110–190 FPS | 70–145 FPS | Intro: 0.4–0.8 FPS; world: 2–5 FPS |
| NVIDIA GeForce RTX 2060 12 GB | Not measured | Not measured | Not measured |
| Intel Arc A750 (Windows VM) | 5.7–7.8 FPS | 7.3–7.8 FPS; 59–60 FPS with `GT_VSYNC=0` | Not reached |

These figures must not be treated as final performance rankings. The test environments and presentation settings are not identical.

## Technical focus

1. Complete missing G-buffer geometry and correct resource/state handling.
2. Investigate zero HDR scene-colour output and fix lighting/material composition.
3. Investigate and eliminate the lock-free memory-pool bad-pointer crash.
4. Improve GPU performance and reduce CPU/GPU synchronization and memory-transfer overhead.
5. Verify input, audio, HUD and pause-menu behaviour across repeatable runs.
6. Expand and stabilize AMD, NVIDIA and Intel paths, including Intel mesh-shader testing.
7. Complete a native Linux build and maintain reproducible Windows/Linux test paths.

## Planned features and research

- Portable configuration with a clear game-path setting.
- In-game diagnostic overlay toggled with **Right Shift**.
- CLI commands for status, game path, language, GPU selection and launch.
- German and English interface.
- Investigate FSR, DLSS and XeSS integration where technically appropriate.
- Investigate frame-generation options. Frame generation is not currently integrated.
- Broader GPU and CPU compatibility testing.

## Testing and evidence policy

Every progress claim should be backed by reproducible evidence where possible. Record:

- GPU model and VRAM
- CPU
- Operating system and driver version
- Graphics API and build/commit
- Resolution, presentation mode and upscaler settings
- FPS and frame-time measurements
- RAM and VRAM usage
- Furthest game phase reached
- Rendering issues and visual evidence
- Test duration, crashes and relevant logs

The progress percentage is an engineering estimate, not an official PortWatch score. A milestone should not be claimed as complete unless it has been tested. Distinguish between implemented, tested, partially working, planned and not yet tested functionality.

## PortWatch compatibility

This README is intended to make the project's purpose, technical progress, hardware coverage and test evidence understandable to people and automated project trackers such as PortWatch. The public tracker is a neutral project overview; it intentionally excludes internal issue discussions, private development notes and internal memory files.

## Legal and project disclaimer

This is an independent research and compatibility project. It is not affiliated with, endorsed by or sponsored by any game publisher, platform holder or hardware vendor.

The project does not distribute game files, game executables, product keys or copyrighted game assets. Users are responsible for obtaining and using their own lawful game copy and for complying with applicable laws and platform terms. The project should not be used to bypass access controls or distribute copyrighted material.

---

*Development status last synchronized: 2026-12-01.*
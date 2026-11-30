# GameTranslator

**You know 😄**

GameTranslator is an experimental compatibility and graphics-translation project exploring how to bring a console game's system, graphics and shader functionality to PC graphics APIs. It aims to translate the required system, graphics and shader functionality between a console environment and PC graphics APIs.

> **Project status:** Active research and development. The game reaches the story mode and initial game-world rendering, but it is **not playable yet**.

## Progress towards "playable with all features" (AMD Radeon RX 9060 XT)

**Overall: ~46% (estimate, 2026-11-30; was ~33% on 2026-11-26)**

```text
[█████████           ] 46%
```

This is an internal estimate of progress towards the long-term goal of a fully playable experience with the intended feature set. It is not an official PortWatch score. The percentage should only change when implementation or test evidence supports the change.

## Project goals

- Investigate and implement compatibility between console system functionality and PC.
- Translate relevant graphics functionality into a PC graphics backend, with Vulkan as a common target where practical.
- Translate native RDNA2 shaders to SPIR-V at runtime.
- Support AMD, NVIDIA and Intel graphics hardware, with vendor-specific paths where required.
- Investigate CPU-side system and platform compatibility, resource management, memory behaviour and texture handling.
- Build a portable application with an in-game overlay and configurable game path.

## Current development status

| Component / feature | Current status |
|---|---|
| Core loader and imports | Partially implemented |
| Vulkan graphics backend | Active development; used in current tests |
| Native RDNA2 shader translation to SPIR-V | Working in current tests |
| Menus and menu backgrounds | Rendering |
| Intro / title cards | Rendering |
| Story mode startup | Reached |
| DirectStorage pack streaming | Working in current tests |
| Initial game-world rendering | Reaches G-buffer, visually incomplete |
| ExecuteIndirect (all five argument types) | Executing |
| DispatchMesh and mesh shaders | Executing |
| Depth passes | Executing |
| G-buffer completeness | Major issues remain |
| Lighting and materials | Not correct yet |
| Story audio and input | Not yet verified |
| Long-term stability | Crashes remain |
| Native Linux build | Not complete; current Linux testing uses the Windows build through Wine 11.22 with RADV |
| Fully playable gameplay | Not reached |

## What is already working

- Project code and shaders execute on the GPU.
- Native RDNA2 shaders are translated to SPIR-V at runtime in current tests.
- Menus, backgrounds and intro/title-card sequences render.
- Story mode starts.
- DirectStorage streams game packs.
- The cutscene camera moves and the world reaches the G-buffer stage.
- ExecuteIndirect supports all five argument types in the current implementation.
- DispatchMesh, mesh shaders and depth passes execute.

## Current blockers

- Large surfaces, especially building walls, are missing from the G-buffer.
- Lighting does not yet produce a correct final image; output can remain dark grey.
- Occasional red frames appear.
- Performance on the RX 9060 XT is currently around 0.4–3 FPS in the story section.
- A lock-free pool bad-pointer crash occurs after approximately 280 seconds on Linux and 173–180 seconds on Windows in the recorded tests.
- Story audio and player input have not yet been verified.
- The project is not yet suitable for a complete or stable playthrough.

## Hardware and test matrix

| GPU | VRAM | Platform / status |
|---|---:|---|
| AMD Radeon RX 9060 XT | 16 GB | Linux; primary AMD test system |
| NVIDIA GeForce RTX 4060 Ti | 16 GB | Windows; primary NVIDIA test system |
| NVIDIA GeForce RTX 5060 | 8 GB | Future optimization and testing |
| NVIDIA GeForce RTX 2060 | 12 GB | Future optimization and testing |
| Intel Arc A750 | 8 GB | Windows; active testing |

The hardware matrix is a development test record, not a compatibility guarantee. Results can differ by driver, operating system, API path and build.

## Recorded performance

These are development observations, not standardized benchmark results.

| GPU | Menus | Loading / story |
|---|---:|---:|
| RX 9060 XT | 160–190 FPS | Story: 0.4–3 FPS |
| RTX 4060 Ti | Around 60 FPS | Loading: 22–38 FPS; story not reached |
| RTX 5060 | Not measured | Not measured |
| RTX 2060 | Not measured | Not measured |
| Intel Arc A750 | Not reached / not measured | Loading: 7.3–7.8 FPS in Windows VM |

Do not compare these numbers as final performance rankings. Test conditions are not yet standardized.

## Technical focus

1. Complete missing G-buffer geometry and correct resource/state handling.
2. Fix lighting, materials and final composition.
3. Investigate and eliminate the lock-free pool bad-pointer crash.
4. Improve GPU performance and reduce CPU/GPU synchronization overhead.
5. Verify input, audio, HUD and pause-menu behaviour.
6. Expand and stabilize AMD, NVIDIA and Intel paths.
7. Complete a native Linux build and maintain reproducible Windows/Linux test paths.

## Planned features and research

- Portable configuration, including a clear game-path setting.
- In-game overlay opened with **Right Shift**.
- CLI commands for status, game path, language and launch.
- German and English interface.
- Investigate FSR, DLSS and XeSS integration where technically and legally appropriate.
- Investigate frame-generation options; frame generation is a goal for research, not a currently integrated feature.
- Broader GPU and CPU compatibility testing.

## Testing and evidence policy

Every progress claim should be backed by reproducible evidence where possible. Record:

- GPU model and VRAM
- CPU
- Operating system and driver version
- Graphics API and build/commit
- Resolution and upscaler settings
- FPS and frame-time measurements
- RAM and VRAM usage
- Game phase reached
- Rendering issues and visual evidence
- Test duration, crashes and relevant logs

The progress percentage is an estimate, not a substitute for milestone evidence. A milestone should not be claimed as complete unless it has been tested.

## PortWatch compatibility

This README is written to make the project's purpose, technical progress, hardware coverage and evidence understandable to people and automated project trackers such as PortWatch.

PortWatch may use public repository information to discover and assess projects. **This tracker repository is private**, so an external public scanner cannot automatically read it while it remains private. The project repository or a separate public project page would need to be publicly accessible, or the PortWatch maintainers would need to add it manually. No repository is made public by this README update.

## Legal and project disclaimer

This is an independent research and compatibility project. It is not affiliated with, endorsed by or sponsored by any game publisher, platform holder or hardware vendor.

The project does not distribute game files, game executables, product keys or copyrighted game assets. Users are responsible for obtaining and using their own lawful game copy and for complying with applicable laws and platform terms. The project should not be used to bypass access controls or distribute copyrighted material.

---

*Development status last documented: 2026-11-30.*

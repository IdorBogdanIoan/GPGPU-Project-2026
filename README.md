# CUDA Physics Sandbox

Real-time 3D rigid-body simulation in C++ with CUDA GPU acceleration. Handles ~5000 dynamic box objects at interactive framerates using GPU-side broad-phase spatial hashing and AABB collision detection.

## Features

- **GPU-accelerated physics** — integration, broad phase and collision resolution run as CUDA kernels
- **Spatial hashing broad phase** — uniform grid hashing instead of O(n²) pair testing
- **AABB narrow phase** — axis-aligned box-box overlap tests with impulse-based resolution
- **Fixed-timestep loop** — deterministic integration decoupled from render framerate
- **Model loading** — meshes imported through Assimp
- **Real-time rendering** — OpenGL via GLFW/GLEW, math via GLM

## Requirements

| Component | Version |
|---|---|
| CUDA Toolkit | 11.x or newer |
| Visual Studio | 2022 (MSVC v143) |
| GPU | NVIDIA, compute capability 6.1+ |
| Dependencies | GLM, GLFW, GLEW, Assimp |

## Build (Windows / Visual Studio)

```
git clone <repo-url>
cd <repo>
```

1. Open the `.sln` in Visual Studio.
2. Set configuration to `Release` / `x64`.
3. Point Include and Library dirs at your GLM / GLFW / GLEW / Assimp installs.
4. In *CUDA C/C++ → Device*, set the target architecture to match your GPU (e.g. `compute_61,sm_61`).
5. Build, then copy `glew32.dll` and `assimp-vc143-mt.dll` next to the executable.

## Configuration

Simulation parameters live at the top of the main source file:

| Parameter | Meaning |
|---|---|
| `NUM_OBJECTS` | Number of dynamic bodies spawned |
| `FIXED_DT` | Physics timestep (default 1/60 s) |
| `GRID_CELL_SIZE` | Spatial hash cell size; tune to ~2× object extent |
| `RESTITUTION` | Collision bounciness, 0–1 |

## Controls

| Key | Action |
|---|---|
| `W A S D` | Move camera |
| Mouse | Look |
| `Space` | Pause / resume simulation |
| `R` | Reset scene |
| `Esc` | Quit |

## Project structure

```
src/
  main.cpp          # window, render loop, fixed-timestep driver
  physics.cu        # CUDA kernels: integration, hashing, collision
  physics.h         # shared host/device declarations
  renderer.cpp      # OpenGL setup, shaders, draw calls
  camera.cpp        # free-fly camera
shaders/
models/
```

## Notes and gotchas

- Declarations shared between `.cpp` and `.cu` translation units must stay declarations only — inline stub bodies in the header cause an ODR violation against the CUDA implementations.
- Every CUDA call is wrapped in an error check; a silent kernel failure shows up as objects freezing rather than as a crash.
- If behaviour does not match the source after an edit, verify the build actually relinked — a stale binary can keep running unnoticed.

## License

MIT

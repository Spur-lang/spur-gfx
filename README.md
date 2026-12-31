# Spur Graphics (`Spur-lang/spur-gfx`)

[![License: MIT](https://img.shields.io/badge/license-MIT-green)](./LICENSE)

First-party **2D/3D GPU engine**, **live native Metal 3 / Vulkan 1.3 / WebGPU bindings**, and **zero-JSPI `spur-web` browser runtime** for the **[Spur](https://spur-lang.org)** programming language.

## Quick Start (`package.spur` + `spur pkg`)

Add `spur::gfx` to your `package.spur` (note: `spur::gfx` depends transitively on `spur::compress` from `Spur-lang/spur-packages` for pure-Spur PNG DEFLATE/zlib codecs):

```spur
package my_game "0.1.0"
  entry app::main
  sources ["src"]
  use spur::gfx "0.1.0" effects [alloc, fs, ffi, hw, io]
  allow_unsafe [spur::gfx, spur::platform]
end
```

Install into `~/.cache/spur/pkg/<sha256>/` or fork locally to experiment with render passes or platform bridges:

```bash
spur pkg update                    # resolve spur::gfx (+ spur::compress) -> spur.lock
spur pkg install                   # frozen install from spur.lock
spur check --audit --write-lock    # pin [unsafe_hashes] in spur.lock

# Fork locally to patch shaders, windowing, or browser bindings
spur pkg fork spur::gfx            # copies into ./forks/spur.gfx + records override in package.spur
```

## Repository Layout

| Directory | Namespaces | Highlights |
| --- | --- | --- |
| [`src/gfx/`](src/gfx) | `spur::gfx`, `spur::gfx::*` | 2D/3D GPU & software rendering (`canvas2d`, `draw2d*`, `draw3d*`, `render_graph*`, `meshlet*`, `cull_gpu*`, `camera3d`, `mesh3d*`, `font*`, `ttf_*`, `glb*`, `png*`, `app*`, `window*`, `quality`, `timestep`, `sw_*`). |
| [`src/platform/`](src/platform) | `spur::platform::*` | Live hardware GPU & windowing: Apple Metal 3 & Objective-C runtime (`metal_*`, `macos_window`), Vulkan 1.3 (`vulkan_*`, `linux_vulkan`, `win32_vulkan`), mobile surfaces, WebGPU/WebGL2, and WebAudio. |
| [`packages/spur-web/`](packages/spur-web) | `packages::spur_web::*` | Zero-dependency, zero-JSPI browser WebAssembly + WebGPU/WebGL2 runtime (`spur_web_runtime.mjs`, `gpu_host.mjs`, `gpu_webgl2.mjs`, `gpu_wgsl_glsl.mjs`, `gpu_input.mjs`, `audio_host.mjs`, `fiber_host.mjs`, `bundler.spur`). |
| [`tests/gpu_hardware/`](tests/gpu_hardware) | `tests::gpu_hardware::*` | Live Apple Metal 3 hardware parity harness and VM oracle. |

## Quick Tests

```bash
# Format & typecheck
spur fmt --check src/gfx/*.spur src/platform/*.spur packages/spur-web/*.spur tests/gpu_hardware/*.spur
spur check --stdlib=/path/to/spur/stdlib src/gfx/*.spur src/platform/*.spur packages/spur-web/spur_web_tests.spur

# Native 2D/3D & platform backend tests
spur test --native --stdlib=/path/to/spur/stdlib --filter spur::gfx::draw2d_tests:: src/gfx/*.spur src/platform/*.spur
spur test --native --stdlib=/path/to/spur/stdlib --filter spur::gfx::draw3d_tests:: src/gfx/*.spur src/platform/*.spur
spur test --native --stdlib=/path/to/spur/stdlib --filter spur::platform::gpu2d_backend_tests src/platform/*.spur

# Zero-JSPI browser runtime tests (Node.js)
node --test packages/spur-web/*_tests.mjs
```

## 6-Repo Spur Ecosystem

| Repository | Scope |
| --- | --- |
| [**`Spur-lang/spur`**](https://github.com/Spur-lang/spur) | Self-hosted compiler (`spur` / `spur3`), `spur-pkg`, lean core stdlib, pure-Spur runtime, proofs |
| [**`Spur-lang/spur-packages`**](https://github.com/Spur-lang/spur-packages) | 10 official packages (`csv`, `sqlite`, `toml`, `compress`, `archive`, `http2`, `ws`, `dns`, `tls_pq`, `audio`) |
| [**`Spur-lang/spur-gfx`**](https://github.com/Spur-lang/spur-gfx) | **This repo** — 2D/3D GPU engine, live Metal 3 / Vulkan 1.3 / WebGPU bindings, `spur-web` runtime |
| [**`Spur-lang/spur-ui`**](https://github.com/Spur-lang/spur-ui) | Cross-platform Web / Desktop / Mobile UI router and deterministic iOS/Android `spur-mobile` bundlers |
| [**`Spur-lang/spur-ai`**](https://github.com/Spur-lang/spur-ai) | Pure-Spur LLM SDK (`spur::ai`) and n-dimensional tensor compute & autograd (`spur::tensor`) |
| [**`Spur-lang/spur-bootstrap`**](https://github.com/Spur-lang/spur-bootstrap) | Frozen Stage-0 Rust seed compiler for reproducible cold bootstrap (accepts `.spur` & `.sal`) |

## License

[MIT](./LICENSE)

# Spur Graphics (`Spur-lang/spur-gfx`)

First-party 2D/3D GPU engine, live native Metal/Vulkan/WebGPU/windowing platform bindings, and zero-JSPI `spur-web` browser runtime for the [Spur](https://github.com/Spur-lang/spur) programming language.

## Repository Layout

| Directory | Namespaces | Description |
| --- | --- | --- |
| [`src/gfx/`](src/gfx) | `spur.gfx`, `spur.gfx.*` | 2D/3D GPU and software rendering engine (`canvas2d`, `draw2d*`, `draw3d*`, `render_graph*`, `meshlet*`, `cull_gpu*`, `camera3d`, `mesh3d*`, `font*`, `ttf_*`, `glb*`, `png*`, `app*`, `window*`, `quality`, `timestep`, `sw_*`). |
| [`src/platform/`](src/platform) | `spur.platform.*` | Live hardware GPU, windowing, and browser bindings: Objective-C runtime & Apple Metal 3 (`objc*`, `metal_*`, `macos_window`), Vulkan 1.3 offscreen/swapchain/2D/3D/indirect (`vulkan_*`, `linux_vulkan`, `win32_vulkan`), mobile surfaces, WebAudio, and WebGPU/WebGL2 (`web_gpu*`, `web_audio`, `mobile_surfaces`). Dynamic library loading (`stdlib::platform::dynlib`) stays in core `spur` `stdlib/`. |
| [`packages/spur-web/`](packages/spur-web) | `packages.spur_web.*` | Zero-dependency, zero-JSPI mobile-first browser WebAssembly + WebGPU/WebGL2 runtime (`spur_web_runtime.mjs`, `gpu_host.mjs`, `gpu_webgl2.mjs`, `gpu_wgsl_glsl.mjs`, `gpu_input.mjs`, `audio_host.mjs`, `fiber_host.mjs`, `bundler.spur`) with deferred canvas acquisition and WebGL2 fallback. |
| [`tests/gpu_hardware/`](tests/gpu_hardware) | `tests.gpu_hardware.*` | Live Apple Metal 3 hardware parity harness and VM oracle (`metal_live_helpers.spur`, `metal_live_parity.spur`, `metal_parity_runner.spur`, `emit_and_vm_oracle.spur`). |

## Package Manifest

`package.spur` declares `package spur_gfx "0.1.0"` with `use spur::compress "0.1.0"` for PNG deflate/zlib encoding and decoding (`src/gfx/png.spur`).

## Verification

### Format & Typecheck

```bash
spur3 fmt --check src/gfx/*.spur src/platform/*.spur packages/spur-web/*.spur tests/gpu_hardware/*.spur
spur3 check --stdlib=/path/to/spur/stdlib src/gfx/*.spur src/platform/*.spur packages/spur-web/spur_web_tests.spur
```

### Native Spot Tests

```bash
spur3 test --native --stdlib=/path/to/spur/stdlib --filter spur::gfx::draw2d_tests:: src/gfx/*.spur src/platform/*.spur
spur3 test --native --stdlib=/path/to/spur/stdlib --filter spur::gfx::draw3d_tests:: src/gfx/*.spur src/platform/*.spur
spur3 test --native --stdlib=/path/to/spur/stdlib --filter spur::platform::gpu2d_backend_tests src/platform/*.spur
spur3 test --native --stdlib=/path/to/spur/stdlib --filter packages::spur_web::tests:: src/platform/web_gpu_types.spur src/platform/web_gpu.spur src/platform/web_gpu_3d.spur packages/spur-web/spur_web_tests.spur
```

### Zero-JSPI Browser Runtime Tests (Node.js)

```bash
node --test packages/spur-web/*_tests.mjs
```

## License

MIT — see [LICENSE](LICENSE).
